# Exposing Pod Information Through Environment Variables (Downward API)

🌍 [Français](README.fr.md) · [Deutsch](README.de.md)

## Context

Applications often need to know about their runtime environment: a Pod name added to every log line to find which instance produced an error, an IP announced to a service-discovery system, the node for per-machine metrics. The Kubernetes **Downward API** provides these values to the container at startup, with no extra code and no permissions on the Kubernetes API.

This README uses a **generic example**: names and chosen fields can be replaced with your own.

## Objectives

- Create a Pod `info-pod` with `restartPolicy: Never`.
- Use a container `info-container` (image `nginx:latest`) with `command: ["sh", "-c"]` and a script in `args` that prints the variables every 10 seconds.
- Define four environment variables fed by `fieldRef`:
  - `NODE_NAME` ← `spec.nodeName`
  - `POD_NAME` ← `metadata.name`
  - `POD_NAMESPACE` ← `metadata.namespace`
  - `POD_IP` ← `status.podIP`
- Check the values with `printenv` inside the Pod.

## How It Works

```
 Pod field              Variable (container)
 ──────────────────     ────────────────────
 spec.nodeName      ──▶ NODE_NAME
 metadata.name      ──▶ POD_NAME
 metadata.namespace ──▶ POD_NAMESPACE
 status.podIP       ──▶ POD_IP
```

Kubernetes reads these fields from the Pod definition and copies them into environment variables when the container starts.

## Prerequisites

- A working Kubernetes cluster.
- `kubectl` configured to access the cluster.

## Manifest

File `info-pod.yaml`:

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

> **Why `args` with `- |`?** `command: ["sh", "-c"]` starts a shell, and `args` holds **a single element**: the whole script. YAML's `|` block keeps the line breaks and the script's indentation.

## Deployment

```bash
kubectl apply -f info-pod.yaml
kubectl get pod info-pod
```

## Verification

```bash
kubectl exec info-pod -- printenv NODE_NAME POD_NAME POD_NAMESPACE POD_IP
kubectl logs info-pod --tail=5
kubectl get pod info-pod -o wide
```

Expected result: four values, in order: node name, `info-pod`, `default` (or your namespace) and a Pod IP. They must match `kubectl get pod info-pod -o wide`.

> `printenv NAME` prints the variable's **value**, not its name. The Pod stays `Running` because the loop never ends.

## Key Concepts

| Concept | Role |
|---|---|
| **Downward API** | Lets a container learn information about its own Pod. |
| **`fieldRef`** | Copies a Pod field (`fieldPath`) into an environment variable. |
| **`command` + `args`** | `command` starts the executable (`sh -c`), `args` provides the script. |
| **`restartPolicy: Never`** | The Pod is not restarted if it stops. |

## Common `fieldPath` Values

| `fieldPath` | Content |
|---|---|
| `metadata.name` | Pod name |
| `metadata.namespace` | Pod namespace |
| `spec.nodeName` | Name of the node running the Pod |
| `spec.serviceAccountName` | ServiceAccount in use (`default` by default) |
| `status.podIP` | Pod IP address |
| `status.hostIP` | Node IP address |

## Example and Counter-Example

| ✅ Good example | ❌ Counter-example | Consequence |
|---|---|---|
| `fieldRef` (capital R) | `fieldref` | Unknown field, manifest rejected: case matters in YAML |
| `args` with `- \|` (multiline block) | One-line script without `;` between commands | Invalid shell syntax or glued commands |
| Consistent script indentation under `- \|` | Mixing spaces and tabs | Invalid YAML |
| `restartPolicy` under the Pod `spec` | Inside the container | Unknown field, manifest rejected |
| `printenv POD_NAME` to read a variable | `echo POD_NAME` | Prints the text "POD_NAME", not its value |
| Value read through `fieldRef` | `POD_NAME: info-pod` hardcoded | Wrong value as soon as the Pod is recreated with another name |
| `image: nginx:latest` | `image: nginx` without a tag | Implicit tag, less explicit |

## Limitations to Know

- **Variables are frozen when the container starts.** If a Pod label or annotation changes afterwards, the variable does not. For values that evolve, use the Downward API through a **volume** (files updated automatically).
- **For resources** (CPU or memory limits), use `resourceFieldRef` instead of `fieldRef`.

## Cleanup

```bash
kubectl delete -f info-pod.yaml
```

Deletion may take around thirty seconds: the shell running as PID 1 ignores the stop signal, so Kubernetes waits for the grace period to end before forcing termination.
