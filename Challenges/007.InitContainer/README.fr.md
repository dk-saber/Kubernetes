# Utiliser un init container pour préparer une application sur Kubernetes

🌍 [English](README.en.md) · [Deutsch](README.de.md)

## Contexte

Certaines applications ont des prérequis qu'on ne peut pas intégrer à l'image : générer un fichier de configuration, attendre qu'une base de données soit joignable, lancer une migration, télécharger des fichiers, corriger des permissions. L'équipe DevOps utilise des **init containers** pour effectuer ces tâches au moment du déploiement, avant le démarrage de l'application.

Ce README teste le mécanisme sur un cas minimal : l'init container écrit un message de bienvenue dans un fichier, puis l'application l'affiche toutes les 5 secondes.

Ce README utilise un **exemple générique** : les noms et les messages peuvent être remplacés par les tiens.

## Objectifs

- Créer un Deployment `init-demo` avec `1` replica et le label `app: init-demo`.
- Ajouter un init container `init-setup` (image `debian:latest`) qui écrit un message dans `/shared/message`.
- Ajouter un conteneur principal `app-main` (image `debian:latest`) qui lit ce fichier toutes les 5 secondes.
- Partager un volume `emptyDir` nommé `shared-volume`, monté sur `/shared` dans les deux conteneurs.

## Fonctionnement

```
 ① init-setup                ② app-main
 ┌───────────────────────┐   ┌───────────────────────┐
 │ écrit /shared/message │──▶│ lit /shared/message   │
 │ puis se termine (0)   │   │ toutes les 5 s        │
 └───────────┬───────────┘   └───────────┬───────────┘
             │ emptyDir : shared-volume  │
             └───────────────────────────┘
```

L'init container s'exécute en premier et doit se terminer avec succès (code 0). Ensuite seulement, Kubernetes démarre le conteneur principal. Le volume appartient au Pod : le fichier écrit par l'init container survit à sa fin.

## Prérequis

- Un cluster Kubernetes fonctionnel.
- L'outil `kubectl` configuré pour accéder au cluster.

## Manifest

Fichier `init-demo.yaml` :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: init-demo
  labels:
    app: init-demo
spec:
  replicas: 1
  selector:
    matchLabels:
      app: init-demo
  template:
    metadata:
      labels:
        app: init-demo
    spec:
      initContainers:
        - name: init-setup
          image: debian:latest
          command: ["/bin/bash", "-c", "echo Init done - Welcome to Acme Corp > /shared/message"]
          volumeMounts:
            - name: shared-volume
              mountPath: /shared
      containers:
        - name: app-main
          image: debian:latest
          command: ["/bin/bash", "-c", "while true; do cat /shared/message; sleep 5; done"]
          volumeMounts:
            - name: shared-volume
              mountPath: /shared
      volumes:
        - name: shared-volume
          emptyDir: {}
```

## Déploiement

```bash
kubectl apply -f init-demo.yaml
kubectl get pods -l app=init-demo -w
```

Le statut passe par `Init:0/1`, puis `PodInitializing`, puis `Running` avec `1/1` (`Ctrl+C` pour quitter le mode `-w`).

## Vérification

```bash
kubectl get deployment init-demo
kubectl logs deployment/init-demo -c app-main --tail=3
kubectl describe pod -l app=init-demo | grep -A8 "Init Containers"
```

Résultat attendu :

- Deployment `READY 1/1` ;
- les logs du conteneur principal répètent `Init done - Welcome to Acme Corp` ;
- l'init container est en `State: Terminated`, `Reason: Completed`, `Exit Code: 0`.

> `kubectl logs ... -c init-setup` n'affiche rien : sa sortie est redirigée vers le fichier et non vers la console. C'est normal.

## Concepts clés

| Concept | Rôle |
|---|---|
| **Init container** | S'exécute avant les conteneurs principaux et doit se terminer avec succès. Plusieurs init containers s'exécutent l'un après l'autre. |
| **emptyDir** | Volume temporaire créé avec le Pod, partagé entre ses conteneurs, supprimé avec lui. |
| **Init container ou sidecar** | L'init container tourne **avant** et **s'arrête** ; le sidecar tourne **pendant**, en parallèle de l'application. |

## Exemple et contre-exemple

| ✅ Bon exemple | ❌ Contre-exemple | Conséquence |
|---|---|---|
| L'init container **se termine** (une commande, puis fin) | Boucle infinie dans l'init container | Le Pod reste bloqué en `Init:0/1`, l'application ne démarre jamais |
| Même volume et même `mountPath` (`/shared`) dans les deux conteneurs | Chemin de montage différent dans le conteneur principal | `cat: No such file` en boucle, alors que le Pod reste `Running` |
| `initContainers` au même niveau que `containers`, sous `spec` du template | `initContainers` placé dans `containers` | Manifest rejeté |
| `command` en 3 éléments : `["/bin/bash","-c","script"]` | Script découpé en plusieurs éléments | Bash n'exécute que le premier mot, le reste devient des arguments |
| `image: debian:latest` | `image: debian` sans tag | Tag implicite, moins explicite |
| Label du template = `selector.matchLabels` | Valeurs différentes | Deployment rejeté par l'API |
| Corriger la commande si l'init échoue | Ignorer le statut `Init:Error` | L'init est relancé en boucle, l'application ne démarre jamais |

> **Diagnostic** : si le Pod ne devient pas `Running`, regarde d'abord `kubectl describe pod -l app=init-demo` (section `Events`), puis `kubectl logs ... -c init-setup`.

## Cas d'usage réels

- Générer un fichier de configuration à partir de variables d'environnement.
- Attendre qu'un service (base de données, API) soit joignable avant de démarrer.
- Lancer une migration de schéma de base de données.
- Télécharger des ressources ou corriger les permissions d'un volume (`chown`).

## Nettoyage

```bash
kubectl delete -f init-demo.yaml
```
