# Persistent Storage on Kubernetes: PersistentVolume, PersistentVolumeClaim, Pod and Service

🌍 [Français](README.fr.md) · [Deutsch](README.de.md)

## Context

A DevOps team is preparing a template to deploy a web application whose **code** must be stored on a persistent volume. If the Pod is deleted or recreated, the files stay on the volume. This is useful for anything that must outlive the Pod: static sites, uploads, application data.

This README uses a **generic example**: names, path and sizes can be replaced with your own.

## Objectives

- Create a `PersistentVolume` `pv-demo`: class `manual`, capacity `2Gi`, mode `ReadWriteOnce`, type `hostPath`, path `/mnt/data`.
- Create a `PersistentVolumeClaim` `pvc-demo`: class `manual`, request `2Gi`, mode `ReadWriteOnce`.
- Create a Pod `web-pod` with a container `web` (image `httpd:2.4`) that mounts the PVC at the web server's document root.
- Create a `NodePort` Service `web-svc` (nodePort `30300`) to expose the web server.

## The Three Storage Objects

| Object | Role | Analogy |
|---|---|---|
| **PersistentVolume (PV)** | The actual storage, declared by the administrator (here a directory on the node) | A storage unit rented by the company |
| **PersistentVolumeClaim (PVC)** | The storage request made by the application | A booking request: "I need 2 Gi" |
| **Pod** | Mounts the PVC in a container | The employee working in the booked unit |

Kubernetes binds a PVC to a free PV with the **same `storageClassName`**, a **capacity at least equal** to the request and **compatible access modes**. A PV is cluster-wide, a PVC belongs to a namespace.

## How It Works

```
 Browser ──▶ <node IP>:30300
                      │
                      ▼
 ┌────────────────────────────────────────┐
 │ Service web-svc                        │
 │ NodePort 30300 → 80                    │
 └────────────────────────────────────────┘
                      ▼
 ┌────────────────────────────────────────┐
 │ Pod web-pod                            │
 │ mount : /usr/local/apache2/htdocs      │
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
 │ Node : /mnt/data                       │
 └────────────────────────────────────────┘
```

## Prerequisites

- A working Kubernetes cluster.
- `kubectl` configured to access the cluster.

## Manifest

File `storage.yaml`:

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

> **Why `/usr/local/apache2/htdocs`?** It is the document root of the official `httpd` image. The mount must be exactly there for the volume to serve as the site's directory.
>
> **Why a label on the Pod?** The Service uses it to select the Pod. Without a label, it would have no target.

## Deployment

```bash
kubectl apply -f storage.yaml
```

## Verification

```bash
kubectl get pv pv-demo
kubectl get pvc pvc-demo
kubectl get pod web-pod
kubectl get svc web-svc
kubectl get endpoints web-svc
```

Expected result:

- PV and PVC with status **`Bound`**;
- Pod `1/1 Running`;
- `NodePort` Service showing `80:30300/TCP`;
- one IP address in the endpoints.

> If the page shows "403 Forbidden" or an empty index, this is normal: the directory is empty, and mounting it on `htdocs` hides the image's default page. Just put an `index.html` in it.

## Where the Volume's Content Lives

With `hostPath`, the content is in the `/mnt/data` directory **of the file system of the node running the Pod**. It is neither in the Pod nor in the PV (which is only a declaration).

```bash
# 1. Find the Pod's node (NODE column)
kubectl get pod web-pod -o wide

# 2a. View the content from the Pod (same content as on the node)
kubectl exec web-pod -- ls -la /usr/local/apache2/htdocs

# 2b. View the content from the node, without SSH
kubectl debug node/<node-name> -it --image=busybox
ls -la /host/mnt/data

# 2c. Or via SSH on the node
ssh <node-name>
ls -la /mnt/data
```

> **`ls -la` shows all files, including hidden ones.** Output showing only `.` and `..` means the directory is empty.

To see the volume fill up:

```bash
kubectl exec web-pod -- sh -c 'echo "Hello from PV" > /usr/local/apache2/htdocs/index.html'
curl http://<node-IP>:30300
```

## Key Concepts

| Concept | Role |
|---|---|
| **StorageClass `manual`** | Simple label linking a hand-made PV to a PVC; no automatic provisioning. |
| **`ReadWriteOnce`** | The volume can be mounted read-write by a single node at a time. |
| **`hostPath`** | Uses a node directory as storage. Suited to tests and single-node clusters. |
| **`claimName`** | Name of the **PVC** (not the PV) the Pod uses. |

## Example and Counter-Example

| ✅ Good example | ❌ Counter-example | Consequence |
|---|---|---|
| Same `storageClassName: manual` on PV and PVC | Different or missing class on one side | PVC stays `Pending`, never bound |
| PVC requests `2Gi` for a `2Gi` PV | PVC requests more than the PV (`5Gi`) | PVC `Pending`: no PV large enough |
| Identical `accessModes` on both sides | Incompatible modes | PVC `Pending` |
| `claimName: pvc-demo` (the **PVC** name) | `claimName: pv-demo` (the PV name) | Pod `Pending`: `persistentvolumeclaim not found` |
| `mountPath: /usr/local/apache2/htdocs` | `/var/www/html` (Apache's root on Debian/Ubuntu) | Wrong directory for this image: the volume is not served |
| Label on the Pod + identical Service `selector` | Pod without a label | Empty endpoints, no access on port 30300 |
| Look for the files on the Pod's node | Look on another machine | Directory missing or empty |

> **Diagnosis**: if the Pod stays `Pending`, run `kubectl describe pod web-pod` (`Events` section). If it is the PVC, run `kubectl describe pvc pvc-demo`.

## Limitations to Know

- **`hostPath` is tied to a node**: on a multi-node cluster, each node has its own `/mnt/data`. If the Pod is recreated on another node, it does not find its files.
- **Reclaim policy**: with a hand-made PV, the default is `Retain`. After the PVC is deleted, the PV becomes `Released` and cannot be reused as is.
- **Security**: `hostPath` gives access to the node's file system, which is risky in production. Prefer network storage (NFS, cloud disk) with a dynamic StorageClass.

## Cleanup

```bash
kubectl delete -f storage.yaml
```

The files in `/mnt/data` remain on the node: that is the point of a persistent volume. Delete them by hand if needed.
