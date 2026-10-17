# Deploying a Node.js Application on Kubernetes

🌍 [Français](README.fr.md) · [Deutsch](README.de.md)

## Context

A development team has finished a Node.js application and wants to deploy it on a Kubernetes cluster. The DevOps team translates these needs into Kubernetes objects: a **Deployment** to run the application in several copies, and a **Service** to make it reachable from outside.

This README uses a **generic example**: names, image and ports can be replaced with your own.

## Objectives

- Create a Deployment `node-app` with `2` replicas, from an image `my-registry/node-app:1.0` (replace with your image).
- Create a `NodePort` Service named `node-app-svc`: `port` `80`, `targetPort` `3000`, `nodePort` `30100`.
- Check that all Pods are `Running` and that the application responds.

## The Three Ports of a Service

| Port | Where it is | Role | In this example |
|---|---|---|---|
| `nodePort` | On every cluster node | Entry point from outside (range 30000-32767) | `30100` |
| `port` | On the Service, inside the cluster | Port other Pods use to reach the Service | `80` |
| `targetPort` | On the Pod | Port the application actually listens on | `3000` |

## Architecture

```
 Client ──▶ <node IP>:30100   (nodePort)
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
      Deployment: node-app (2 replicas)
```

## Prerequisites

- A working Kubernetes cluster.
- `kubectl` configured to access the cluster.
- An application image reachable by the cluster.

## Manifest

File `node-app.yaml`:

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

## Deployment

```bash
kubectl apply -f node-app.yaml
kubectl get pods -l app=node-app -w
```

Wait until both Pods are `1/1 Running` (`Ctrl+C` to leave the `-w` mode).

## Verification

```bash
kubectl get deployment node-app
kubectl get pods -l app=node-app -o wide
kubectl get svc node-app-svc
kubectl get endpoints node-app-svc
curl http://<node-IP>:30100
```

Expected result:

- Deployment `READY 2/2`;
- 2 Pods `Running`;
- `NodePort` Service showing `80:30100/TCP`;
- 2 IP addresses in the endpoints;
- the application's response with `curl` or in the browser.

## Key Concepts

| Concept | Role |
|---|---|
| **Deployment** | Keeps the desired number of Pods and automatically recreates failed ones. |
| **Replicas** | Several copies of the application: higher availability and load spread. |
| **NodePort Service** | Stable entry point that spreads requests across Pods and opens a port on every node. |
| **Labels / selector** | Link the Service to the Pods: it routes to those whose labels match its `selector`. |

## Example and Counter-Example

| ✅ Good example | ❌ Counter-example | Consequence |
|---|---|---|
| Service `selector` = Pod label (`app: node-app`) | Different label on the Pods | Empty endpoints: no response |
| `targetPort` = real application port (`3000`) | `targetPort: 80` while the app listens on 3000 | Connection refused |
| `nodePort` within 30000-32767 and free | A port outside the range, or already used | Rejected by the API |
| Exact image name | Typo in the image | `ImagePullBackOff` |
| Wait for `Running` before testing | Testing during `ContainerCreating` | Page unreachable although everything is fine |
| `kubectl apply -f` with a defined nodePort | `kubectl expose` hoping to fix the nodePort | A random nodePort is assigned |

## Going Further

- Add a `readinessProbe`: the Service only sends traffic to Pods that are really ready.
- Define `resources` (requests/limits) so one Pod cannot consume the whole node.
- In production, prefer an Ingress or a LoadBalancer in front of the Service.

## Cleanup

```bash
kubectl delete -f node-app.yaml
```
