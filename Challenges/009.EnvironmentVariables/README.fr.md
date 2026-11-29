# Exposer les informations d'un Pod via des variables d'environnement (Downward API)

🌍 [English](README.en.md) · [Deutsch](README.de.md)

## Contexte

Les applications ont souvent besoin de connaître leur environnement d'exécution : un nom de Pod ajouté à chaque ligne de log pour retrouver quelle instance a produit une erreur, une IP annoncée à un système de découverte de services, le nœud pour des métriques par machine. La **Downward API** de Kubernetes fournit ces valeurs au conteneur au démarrage, sans code supplémentaire et sans droits sur l'API Kubernetes.

Ce README utilise un **exemple générique** : les noms et les champs choisis peuvent être remplacés par les tiens.

## Objectifs

- Créer un Pod `info-pod` avec `restartPolicy: Never`.
- Utiliser un conteneur `info-container` (image `nginx:latest`) avec `command: ["sh", "-c"]` et un script en `args` qui affiche les variables toutes les 10 secondes.
- Définir quatre variables d'environnement alimentées par `fieldRef` :
  - `NODE_NAME` ← `spec.nodeName`
  - `POD_NAME` ← `metadata.name`
  - `POD_NAMESPACE` ← `metadata.namespace`
  - `POD_IP` ← `status.podIP`
- Vérifier les valeurs avec `printenv` dans le Pod.

## Fonctionnement

```
 Champ du Pod           Variable (conteneur)
 ──────────────────     ────────────────────
 spec.nodeName      ──▶ NODE_NAME
 metadata.name      ──▶ POD_NAME
 metadata.namespace ──▶ POD_NAMESPACE
 status.podIP       ──▶ POD_IP
```

Kubernetes lit ces champs dans la définition du Pod et les copie dans les variables d'environnement au démarrage du conteneur.

## Prérequis

- Un cluster Kubernetes fonctionnel.
- L'outil `kubectl` configuré pour accéder au cluster.

## Manifest

Fichier `info-pod.yaml` :

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: info-pod
spec:
  restartPolicy: Never
  containers:
    - name: info-container
      image: nginx:latest
      command: ["sh", "-c"]
      args:
        - |
          while true; do
            echo '';
            printenv NODE_NAME POD_NAME;
            printenv POD_NAMESPACE POD_IP;
            sleep 10;
          done;
      env:
        - name: NODE_NAME
          valueFrom:
            fieldRef:
              fieldPath: spec.nodeName
        - name: POD_NAME
          valueFrom:
            fieldRef:
              fieldPath: metadata.name
        - name: POD_NAMESPACE
          valueFrom:
            fieldRef:
              fieldPath: metadata.namespace
        - name: POD_IP
          valueFrom:
            fieldRef:
              fieldPath: status.podIP
```

> **Pourquoi `args` avec `- |` ?** `command: ["sh", "-c"]` lance un shell, et `args` contient **un seul élément** : le script entier. Le bloc `|` de YAML conserve les retours à la ligne et l'indentation du script.

## Déploiement

```bash
kubectl apply -f info-pod.yaml
kubectl get pod info-pod
```

## Vérification

```bash
kubectl exec info-pod -- printenv NODE_NAME POD_NAME POD_NAMESPACE POD_IP
kubectl logs info-pod --tail=5
kubectl get pod info-pod -o wide
```

Résultat attendu : quatre valeurs, dans l'ordre : nom du nœud, `info-pod`, `default` (ou ton namespace) et une IP de Pod. Elles doivent correspondre à `kubectl get pod info-pod -o wide`.

> `printenv NOM` affiche la **valeur** de la variable, pas son nom. Le Pod reste `Running` car la boucle ne se termine jamais.

## Concepts clés

| Concept | Rôle |
|---|---|
| **Downward API** | Permet à un conteneur de connaître des informations sur son propre Pod. |
| **`fieldRef`** | Copie un champ du Pod (`fieldPath`) dans une variable d'environnement. |
| **`command` + `args`** | `command` lance l'exécutable (`sh -c`), `args` fournit le script. |
| **`restartPolicy: Never`** | Le Pod n'est pas relancé s'il s'arrête. |

## Champs courants du `fieldPath`

| `fieldPath` | Contenu |
|---|---|
| `metadata.name` | Nom du Pod |
| `metadata.namespace` | Namespace du Pod |
| `spec.nodeName` | Nom du nœud qui exécute le Pod |
| `spec.serviceAccountName` | ServiceAccount utilisé (`default` par défaut) |
| `status.podIP` | Adresse IP du Pod |
| `status.hostIP` | Adresse IP du nœud |

## Exemple et contre-exemple

| ✅ Bon exemple | ❌ Contre-exemple | Conséquence |
|---|---|---|
| `fieldRef` (R majuscule) | `fieldref` | Champ inconnu, manifest rejeté : en YAML, la casse compte |
| `args` avec `- \|` (bloc multiligne) | Script sur une ligne sans `;` entre les commandes | Syntaxe shell invalide ou commandes collées |
| Indentation du script cohérente sous `- \|` | Mélange d'espaces et de tabulations | YAML invalide |
| `restartPolicy` dans `spec` du Pod | Dans le conteneur | Champ inconnu, manifest rejeté |
| `printenv POD_NAME` pour lire une variable | `echo POD_NAME` | Affiche le texte « POD_NAME », pas sa valeur |
| Valeur lue par `fieldRef` | `POD_NAME: info-pod` écrit en dur | Valeur fausse dès que le Pod est recréé avec un autre nom |
| `image: nginx:latest` | `image: nginx` sans tag | Tag implicite, moins explicite |

## Limites à connaître

- **Les variables sont figées au démarrage du conteneur.** Si un label ou une annotation du Pod change ensuite, la variable ne change pas. Pour des valeurs qui évoluent, on utilise la Downward API par **volume** (fichiers mis à jour automatiquement).
- **Pour les ressources** (limites de CPU ou de mémoire), on utilise `resourceFieldRef` et non `fieldRef`.

## Nettoyage

```bash
kubectl delete -f info-pod.yaml
```

La suppression peut prendre une trentaine de secondes : le shell qui tourne en PID 1 ignore le signal d'arrêt, donc Kubernetes attend la fin du délai de grâce avant de forcer l'arrêt.
