# Using an Init Container to Prepare an Application on Kubernetes

🌍 [Français](README.fr.md) · [Deutsch](README.de.md)

## Context

Some applications have prerequisites that cannot be built into the image: generating a configuration file, waiting for a database to become reachable, running a migration, downloading files, fixing permissions. The DevOps team uses **init containers** to perform these tasks at deployment time, before the application starts.

This README tests the mechanism on a minimal case: the init container writes a welcome message to a file, then the application prints it every 5 seconds.

This README uses a **generic example**: names and messages can be replaced with your own.

## Objectives

- Create a Deployment `init-demo` with `1` replica and the label `app: init-demo`.
- Add an init container `init-setup` (image `debian:latest`) that writes a message to `/shared/message`.
- Add a main container `app-main` (image `debian:latest`) that reads this file every 5 seconds.
- Share an `emptyDir` volume named `shared-volume`, mounted at `/shared` in both containers.

## How It Works

```
 ① init-setup                 ② app-main
 ┌────────────────────────┐   ┌────────────────────────┐
 │ writes /shared/message │──▶│ reads /shared/message  │
 │ then exits (0)         │   │ every 5 s              │
 └────────────┬───────────┘   └────────────┬───────────┘
              │ emptyDir : shared-volume   │
              └────────────────────────────┘
```

The init container runs first and must finish successfully (exit code 0). Only then does Kubernetes start the main container. The volume belongs to the Pod: the file written by the init container outlives it.

## Prerequisites

- A working Kubernetes cluster.
- `kubectl` configured to access the cluster.

## Manifest

File `init-demo.yaml`:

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

## Deployment

```bash
kubectl apply -f init-demo.yaml
kubectl get pods -l app=init-demo -w
```

The status goes through `Init:0/1`, then `PodInitializing`, then `Running` with `1/1` (`Ctrl+C` to leave the `-w` mode).

## Verification

```bash
kubectl get deployment init-demo
kubectl logs deployment/init-demo -c app-main --tail=3
kubectl describe pod -l app=init-demo | grep -A8 "Init Containers"
```

Expected result:

- Deployment `READY 1/1`;
- the main container's logs repeat `Init done - Welcome to Acme Corp`;
- the init container shows `State: Terminated`, `Reason: Completed`, `Exit Code: 0`.

> `kubectl logs ... -c init-setup` prints nothing: its output is redirected to the file, not to the console. This is normal.

## Key Concepts

| Concept | Role |
|---|---|
| **Init container** | Runs before the main containers and must finish successfully. Several init containers run one after another. |
| **emptyDir** | Temporary volume created with the Pod, shared between its containers, deleted with it. |
| **Init container vs sidecar** | The init container runs **before** and **stops**; the sidecar runs **alongside** the application. |

## Example and Counter-Example

| ✅ Good example | ❌ Counter-example | Consequence |
|---|---|---|
| The init container **finishes** (one command, then done) | Infinite loop in the init container | The Pod stays stuck in `Init:0/1`, the application never starts |
| Same volume and same `mountPath` (`/shared`) in both containers | Different mount path in the main container | `cat: No such file` in a loop, while the Pod stays `Running` |
| `initContainers` at the same level as `containers`, under the template `spec` | `initContainers` placed inside `containers` | Manifest rejected |
| `command` with 3 elements: `["/bin/bash","-c","script"]` | Script split into several elements | Bash only runs the first word, the rest become arguments |
| `image: debian:latest` | `image: debian` without a tag | Implicit tag, less explicit |
| Template label = `selector.matchLabels` | Different values | Deployment rejected by the API |
| Fix the command if the init fails | Ignore the `Init:Error` status | The init is retried in a loop, the application never starts |

> **Diagnosis**: if the Pod does not become `Running`, first check `kubectl describe pod -l app=init-demo` (`Events` section), then `kubectl logs ... -c init-setup`.

## Real-World Use Cases

- Generating a configuration file from environment variables.
- Waiting for a service (database, API) to be reachable before starting.
- Running a database schema migration.
- Downloading resources or fixing a volume's permissions (`chown`).

## Cleanup

```bash
kubectl delete -f init-demo.yaml
```
