# Déployer une application Node.js sur Kubernetes

🌍 [English](README.en.md) · [Deutsch](README.de.md)

## Contexte

Une équipe de développement a terminé une application Node.js et souhaite la déployer sur un cluster Kubernetes. L'équipe DevOps traduit ces besoins en objets Kubernetes : un **Deployment** pour exécuter l'application en plusieurs exemplaires, et un **Service** pour la rendre accessible depuis l'extérieur.

Ce README utilise un **exemple générique** : les noms, l'image et les ports peuvent être remplacés par les tiens.

## Objectifs

- Créer un Deployment `node-app` avec `2` replicas, à partir d'une image `my-registry/node-app:1.0` (à remplacer par ton image).
- Créer un Service `NodePort` nommé `node-app-svc` : `port` `80`, `targetPort` `3000`, `nodePort` `30100`.
- Vérifier que tous les Pods sont à l'état `Running` et que l'application répond.

## Les trois ports d'un Service

| Port | Où il se trouve | Rôle | Dans cet exemple |
|---|---|---|---|
| `nodePort` | Sur chaque nœud du cluster | Porte d'entrée depuis l'extérieur (plage 30000-32767) | `30100` |
| `port` | Sur le Service, dans le cluster | Port utilisé par les autres Pods pour joindre le Service | `80` |
| `targetPort` | Sur le Pod | Port où l'application écoute réellement | `3000` |

## Architecture

```
 Client ──▶ <IP d'un nœud>:30100   (nodePort)
                │
     ┌──────────▼──────────┐
     │ Service node-app-svc│
     │ port 80 → 3000      │
     └─────┬─────────┬─────┘
           ▼         ▼
      ┌────────┐ ┌────────┐
      │ Pod 1  │ │ Pod 2  │
      │ :3000  │ │ :3000  │
      └────────┘ └────────┘
      Deployment : node-app (2 replicas)
```

## Prérequis

- Un cluster Kubernetes fonctionnel.
- L'outil `kubectl` configuré pour accéder au cluster.
- Une image de l'application accessible par le cluster.

## Manifest

Fichier `node-app.yaml` :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: node-app
  labels:
    app: node-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: node-app
  template:
    metadata:
      labels:
        app: node-app
    spec:
      containers:
        - name: node-app
          image: my-registry/node-app:1.0
          ports:
            - containerPort: 3000
---
apiVersion: v1
kind: Service
metadata:
  name: node-app-svc
spec:
  type: NodePort
  selector:
    app: node-app
  ports:
    - port: 80
      targetPort: 3000
      nodePort: 30100
```

## Déploiement

```bash
kubectl apply -f node-app.yaml
kubectl get pods -l app=node-app -w
```

Attends que les 2 Pods soient `1/1 Running` (`Ctrl+C` pour quitter le mode `-w`).

## Vérification

```bash
kubectl get deployment node-app
kubectl get pods -l app=node-app -o wide
kubectl get svc node-app-svc
kubectl get endpoints node-app-svc
curl http://<IP-d-un-nœud>:30100
```

Résultat attendu :

- Deployment `READY 2/2` ;
- 2 Pods `Running` ;
- Service `NodePort` avec `80:30100/TCP` ;
- 2 adresses IP dans les endpoints ;
- la réponse de l'application avec `curl` ou dans le navigateur.

## Concepts clés

| Concept | Rôle |
|---|---|
| **Deployment** | Maintient le nombre voulu de Pods et recrée automatiquement ceux qui tombent. |
| **Replicas** | Plusieurs exemplaires de l'application : disponibilité accrue et trafic réparti. |
| **Service NodePort** | Point d'entrée stable qui répartit les requêtes entre les Pods et ouvre un port sur chaque nœud. |
| **Labels / selector** | Lient le Service aux Pods : il route vers ceux dont les labels correspondent à son `selector`. |

## Exemple et contre-exemple

| ✅ Bon exemple | ❌ Contre-exemple | Conséquence |
|---|---|---|
| `selector` du Service = label des Pods (`app: node-app`) | Label différent côté Pods | Endpoints vides : aucune réponse |
| `targetPort` = port réel de l'application (`3000`) | `targetPort: 80` alors que l'application écoute sur 3000 | Connexion refusée |
| `nodePort` dans la plage 30000-32767 et libre | Un port hors plage, ou déjà utilisé | Refusé par l'API |
| Nom d'image exact | Faute de frappe dans l'image | `ImagePullBackOff` |
| Attendre `Running` avant de tester | Tester pendant `ContainerCreating` | Page inaccessible alors que tout est normal |
| `kubectl apply -f` avec un nodePort défini | `kubectl expose` en espérant fixer le nodePort | Un nodePort aléatoire est attribué |

## Pour aller plus loin

- Ajouter une `readinessProbe` : le Service n'envoie du trafic qu'aux Pods réellement prêts.
- Définir des `resources` (requests/limits) pour éviter qu'un Pod consomme tout le nœud.
- En production, préférer un Ingress ou un LoadBalancer devant le Service.

## Nettoyage

```bash
kubectl delete -f node-app.yaml
```
