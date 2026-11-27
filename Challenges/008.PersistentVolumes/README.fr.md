# Stockage persistant sur Kubernetes : PersistentVolume, PersistentVolumeClaim, Pod et Service

🌍 [English](README.en.md) · [Deutsch](README.de.md)

## Contexte

Une équipe DevOps prépare un template pour déployer une application web dont le **code** doit être stocké sur un volume persistant. Si le Pod est supprimé ou recréé, les fichiers restent sur le volume. C'est utile pour tout ce qui doit survivre au Pod : sites statiques, uploads, données applicatives.

Ce README utilise un **exemple générique** : les noms, le chemin et les tailles peuvent être remplacés par les tiens.

## Objectifs

- Créer un `PersistentVolume` `pv-demo` : classe `manual`, capacité `2Gi`, mode `ReadWriteOnce`, type `hostPath`, chemin `/mnt/data`.
- Créer un `PersistentVolumeClaim` `pvc-demo` : classe `manual`, demande de `2Gi`, mode `ReadWriteOnce`.
- Créer un Pod `web-pod` avec un conteneur `web` (image `httpd:2.4`) qui monte le PVC sur la racine web du serveur.
- Créer un Service `NodePort` `web-svc` (nodePort `30300`) pour exposer le serveur web.

## Les trois objets de stockage

| Objet | Rôle | Analogie |
|---|---|---|
| **PersistentVolume (PV)** | Le stockage réel, déclaré par l'administrateur (ici un dossier sur le nœud) | Un local de stockage loué par l'entreprise |
| **PersistentVolumeClaim (PVC)** | La demande de stockage faite par l'application | Une demande de réservation : « il me faut 2 Gi » |
| **Pod** | Monte le PVC dans un conteneur | L'employé qui travaille dans le local réservé |

Kubernetes associe un PVC à un PV libre qui a la **même `storageClassName`**, une **capacité au moins égale** à la demande et des **modes d'accès compatibles**. Un PV est global au cluster, un PVC appartient à un namespace.

## Fonctionnement

```
 Navigateur ──▶ <IP d'un nœud>:30300
                      │
                      ▼
 ┌────────────────────────────────────────┐
 │ Service web-svc                        │
 │ NodePort 30300 → 80                    │
 └────────────────────────────────────────┘
                      ▼
 ┌────────────────────────────────────────┐
 │ Pod web-pod                            │
 │ montage : /usr/local/apache2/htdocs    │
 └────────────────────────────────────────┘
                      ▼ claimName
 ┌────────────────────────────────────────┐
 │ PVC pvc-demo                           │
 │ 2Gi · manual · ReadWriteOnce           │
 └────────────────────────────────────────┘
                      ▼ Bound
 ┌────────────────────────────────────────┐
 │ PV pv-demo                             │
 │ 2Gi · manual · hostPath                │
 └────────────────────────────────────────┘
                      ▼ hostPath
 ┌────────────────────────────────────────┐
 │ Nœud : /mnt/data                       │
 └────────────────────────────────────────┘
```

## Prérequis

- Un cluster Kubernetes fonctionnel.
- L'outil `kubectl` configuré pour accéder au cluster.

## Manifest

Fichier `storage.yaml` :

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-demo
spec:
  storageClassName: manual
  capacity:
    storage: 2Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: /mnt/data
    type: DirectoryOrCreate
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-demo
spec:
  storageClassName: manual
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 2Gi
---
apiVersion: v1
kind: Pod
metadata:
  name: web-pod
  labels:
    app: web-pod
spec:
  volumes:
    - name: web-storage
      persistentVolumeClaim:
        claimName: pvc-demo
  containers:
    - name: web
      image: httpd:2.4
      ports:
        - containerPort: 80
      volumeMounts:
        - name: web-storage
          mountPath: /usr/local/apache2/htdocs
---
apiVersion: v1
kind: Service
metadata:
  name: web-svc
spec:
  type: NodePort
  selector:
    app: web-pod
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30300
```

> **Pourquoi `/usr/local/apache2/htdocs` ?** C'est la racine web de l'image officielle `httpd`. Le montage doit être exactement à cet endroit pour que le volume serve de dossier du site.
>
> **Pourquoi un label sur le Pod ?** Le Service s'en sert pour sélectionner le Pod. Sans label, il n'aurait aucune cible.

## Déploiement

```bash
kubectl apply -f storage.yaml
```

## Vérification

```bash
kubectl get pv pv-demo
kubectl get pvc pvc-demo
kubectl get pod web-pod
kubectl get svc web-svc
kubectl get endpoints web-svc
```

Résultat attendu :

- PV et PVC en statut **`Bound`** ;
- Pod `1/1 Running` ;
- Service `NodePort` avec `80:30300/TCP` ;
- une adresse IP dans les endpoints.

> Si la page affiche « 403 Forbidden » ou un index vide, c'est normal : le dossier est vide, et le monter sur `htdocs` masque la page par défaut de l'image. Il suffit d'y placer un `index.html`.

## Où se trouve le contenu du volume

Avec `hostPath`, le contenu est dans le dossier `/mnt/data` **du système de fichiers du nœud où tourne le Pod**. Ce n'est ni dans le Pod, ni dans le PV (qui n'est qu'une déclaration).

```bash
# 1. Trouver le nœud du Pod (colonne NODE)
kubectl get pod web-pod -o wide

# 2a. Voir le contenu depuis le Pod (même contenu que sur le nœud)
kubectl exec web-pod -- ls -la /usr/local/apache2/htdocs

# 2b. Voir le contenu depuis le nœud, sans SSH
kubectl debug node/<nom-du-nœud> -it --image=busybox
ls -la /host/mnt/data

# 2c. Ou en SSH sur le nœud
ssh <nom-du-nœud>
ls -la /mnt/data
```

> **`ls -la` affiche tous les fichiers, y compris les fichiers cachés.** Une sortie qui ne montre que `.` et `..` signifie que le dossier est vide.

Pour voir le volume se remplir :

```bash
kubectl exec web-pod -- sh -c 'echo "Hello from PV" > /usr/local/apache2/htdocs/index.html'
curl http://<IP-d-un-nœud>:30300
```

## Concepts clés

| Concept | Rôle |
|---|---|
| **StorageClass `manual`** | Simple étiquette qui relie un PV créé à la main à un PVC ; aucun provisionnement automatique. |
| **`ReadWriteOnce`** | Le volume peut être monté en lecture-écriture par un seul nœud à la fois. |
| **`hostPath`** | Utilise un dossier du nœud comme stockage. Adapté aux tests et aux clusters à un nœud. |
| **`claimName`** | Nom du **PVC** (et non du PV) que le Pod utilise. |

## Exemple et contre-exemple

| ✅ Bon exemple | ❌ Contre-exemple | Conséquence |
|---|---|---|
| Même `storageClassName: manual` côté PV et PVC | Classe différente ou absente d'un côté | PVC en `Pending`, jamais associé |
| PVC demande `2Gi` pour un PV de `2Gi` | PVC demande plus que le PV (`5Gi`) | PVC en `Pending` : aucun PV assez grand |
| `accessModes` identiques des deux côtés | Modes incompatibles | PVC en `Pending` |
| `claimName: pvc-demo` (nom du **PVC**) | `claimName: pv-demo` (nom du PV) | Pod en `Pending` : `persistentvolumeclaim not found` |
| `mountPath: /usr/local/apache2/htdocs` | `/var/www/html` (racine d'Apache sur Debian/Ubuntu) | Mauvais dossier pour cette image : le volume n'est pas servi |
| Label sur le Pod + `selector` identique dans le Service | Pod sans label | Endpoints vides, aucun accès sur le port 30300 |
| Chercher les fichiers sur le nœud du Pod | Chercher sur une autre machine | Dossier absent ou vide |

> **Diagnostic** : si le Pod reste en `Pending`, lance `kubectl describe pod web-pod` (section `Events`). Si c'est le PVC, lance `kubectl describe pvc pvc-demo`.

## Limites à connaître

- **`hostPath` est lié à un nœud** : sur un cluster à plusieurs nœuds, chaque nœud a son propre `/mnt/data`. Si le Pod est recréé sur un autre nœud, il ne retrouve pas ses fichiers.
- **Politique de rétention** : avec un PV créé à la main, la valeur par défaut est `Retain`. Après suppression du PVC, le PV passe en `Released` et ne peut pas être réutilisé tel quel.
- **Sécurité** : `hostPath` donne accès au système de fichiers du nœud, ce qui est risqué en production. On préfère un stockage réseau (NFS, disque cloud) avec une StorageClass dynamique.

## Nettoyage

```bash
kubectl delete -f storage.yaml
```

Les fichiers du dossier `/mnt/data` restent sur le nœud : c'est le but d'un volume persistant. Supprime-les à la main si besoin.
