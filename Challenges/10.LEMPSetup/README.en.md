# Deploying a LEMP Stack (Nginx, PHP-FPM, MySQL) on Kubernetes

🌍 [Français](README.fr.md) · [Deutsch](README.de.md)

## Context

A DevOps team wants to put a website online with **Nginx** as the web server, **PHP-FPM** to run the PHP code and **MySQL** as the database. Code, configuration and secrets are kept separate: the PHP configuration comes from a **ConfigMap**, the database credentials come from a **Secret**, and nothing sensitive is hardcoded in the code or in the manifests.

This README uses a **generic example**: names, ports and values can be replaced with your own.

## Objectives

- Create a Secret `db-credentials` holding the MySQL credentials.
- Create a ConfigMap `php-settings` containing `variables_order = "EGPCS"` for `php.ini`.
- Create a Deployment `lemp-app` with two containers:
  - `web-container`: image `webdevops/php-nginx:alpine-3-php7`, with the ConfigMap mounted at `/opt/docker/etc/php/php.ini`;
  - `db-container`: image `mysql:5.6`.
- Provide the variables `MYSQL_ROOT_PASSWORD`, `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD` and `MYSQL_HOST` from the Secret, using the `env` field (not `envFrom`).
- Create a `NodePort` Service `lemp-web-svc` (nodePort `30400`) and a Service `lemp-db-svc` (port `3306`).
- Copy an `index.php` file into `/app` of the web container, reading the credentials from environment variables.

## Architecture

```
 Browser ──▶ <node IP>:30400
                     │
            ┌────────▼─────────┐
            │ lemp-web-svc :80 │
            └────────┬─────────┘
                     ▼
┌─────────────── Pod lemp-app ───────────────┐
│ ┌──────────────┐          ┌──────────────┐ │
│ │ web-container│─ 3306 ──▶│ db-container │ │
│ │ Nginx+PHP-FPM│ 127.0.0.1│ MySQL 5.6    │ │
│ └──────┬───────┘          └──────────────┘ │
│        │ php.ini : ConfigMap php-settings  │
│        └ env     : Secret db-credentials   │
└────────────────────────────────────────────┘
   Deployment: lemp-app (1 replica)
```

> **LEMP or LAMP?** The difference is the web server: Nginx in LEMP, Apache in LAMP. Here, the `webdevops/php-nginx` image bundles Nginx **and** PHP-FPM in the same container: Nginx forwards `.php` requests to PHP-FPM, which runs the code.

## Prerequisites

- A working Kubernetes cluster.
- `kubectl` configured to access the cluster.
- A test `index.php` file (see step 3).

## Step 1: Create the Secret

Secrets must exist **before** the Deployment, otherwise the Pod stays in `CreateContainerConfigError`. Replace the values in angle brackets with your own and never write them to a versioned file.

```bash
kubectl create secret generic db-credentials \
  --from-literal=root-password='<ROOT_PASSWORD>' \
  --from-literal=database='appdb' \
  --from-literal=username='appuser' \
  --from-literal=password='<USER_PASSWORD>' \
  --from-literal=host='127.0.0.1'
```

> **Why `127.0.0.1` and not `localhost`?** Both containers share the Pod's network, so they reach each other locally. But with `mysqli`, the value `localhost` requests a Unix socket connection, which does not exist inside the web container. `127.0.0.1` forces a TCP connection.

## Step 2: Manifest

File `lemp.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: php-settings
data:
  php.ini: |
    variables_order = "EGPCS"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: lemp-app
  labels:
    app: lemp-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: lemp-app
  template:
    metadata:
      labels:
        app: lemp-app
    spec:
      volumes:
        - name: php-config-volume
          configMap:
            name: php-settings
      containers:
        - name: web-container
          image: webdevops/php-nginx:alpine-3-php7
          ports:
            - containerPort: 80
          volumeMounts:
            - name: php-config-volume
              mountPath: /opt/docker/etc/php/php.ini
              subPath: php.ini
          env:
            - name: MYSQL_ROOT_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: db-credentials
                  key: root-password
            - name: MYSQL_DATABASE
              valueFrom:
                secretKeyRef:
                  name: db-credentials
                  key: database
            - name: MYSQL_USER
              valueFrom:
                secretKeyRef:
                  name: db-credentials
                  key: username
            - name: MYSQL_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: db-credentials
                  key: password
            - name: MYSQL_HOST
              valueFrom:
                secretKeyRef:
                  name: db-credentials
                  key: host
        - name: db-container
          image: mysql:5.6
          ports:
            - containerPort: 3306
          env:
            - name: MYSQL_ROOT_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: db-credentials
                  key: root-password
            - name: MYSQL_DATABASE
              valueFrom:
                secretKeyRef:
                  name: db-credentials
                  key: database
            - name: MYSQL_USER
              valueFrom:
                secretKeyRef:
                  name: db-credentials
                  key: username
            - name: MYSQL_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: db-credentials
                  key: password
---
apiVersion: v1
kind: Service
metadata:
  name: lemp-web-svc
spec:
  type: NodePort
  selector:
    app: lemp-app
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30400
---
apiVersion: v1
kind: Service
metadata:
  name: lemp-db-svc
spec:
  selector:
    app: lemp-app
  ports:
    - port: 3306
      targetPort: 3306
```

```bash
kubectl apply -f lemp.yaml
kubectl get pods -l app=lemp-app -w
```

Wait until the Pod is `2/2 Running` (`Ctrl+C` to leave the `-w` mode).

> **Note**: the `mysql` image does not use `MYSQL_HOST`. This variable is only given to the web container, which needs it to connect.

## Step 3: Write `index.php`

Rewrite the file **in full**: credentials are read with `getenv()`, never hardcoded.

```php
<?php
$dbhost = getenv('MYSQL_HOST');
$dbuser = getenv('MYSQL_USER');
$dbpass = getenv('MYSQL_PASSWORD');
$dbname = getenv('MYSQL_DATABASE');

$link = mysqli_connect($dbhost, $dbuser, $dbpass, $dbname);
if (!$link) {
    die('Could not connect: ' . mysqli_connect_error());
}
echo 'Connected successfully';
mysqli_close($link);
```

## Step 4: Copy the file into the web container

The name of a Pod managed by a Deployment contains a **random suffix** and changes every time it is recreated. Read it before copying:

```bash
kubectl get pods -l app=lemp-app
```

Then copy the file using the displayed name (the name below is an example to replace) and the `-c` option to target the right container:

```bash
kubectl cp ./index.php \
  lemp-app-xxxxxxxxx-yyyyy:/app/index.php \
  -c web-container
```

Automatic version, which avoids retyping the name:

```bash
POD=$(kubectl get pod -l app=lemp-app -o jsonpath='{.items[0].metadata.name}')
kubectl cp ./index.php $POD:/app/index.php -c web-container
```

> The `$POD` variable only exists in the terminal where you defined it. If you switch terminals, run the first line again.

If `kubectl cp` fails (no `tar` in the image):

```bash
kubectl exec -i $POD -c web-container -- sh -c 'cat > /app/index.php' < ./index.php
```

## Verification

```bash
kubectl get pods -l app=lemp-app
kubectl get svc lemp-web-svc lemp-db-svc

# The file is in the container, with no hardcoded value
kubectl exec $POD -c web-container -- cat /app/index.php

# Injected variables (passwords masked)
kubectl exec $POD -c web-container -- env | grep MYSQL | sed 's/PASSWORD=.*/PASSWORD=***/'

curl http://<node-IP>:30400
```

Expected result: `Connected successfully`.

> **Be patient**: MySQL 5.6 takes about 30 seconds to initialize its database. During that time the page shows a connection error although everything is fine. Retry after a minute.

## Key Concepts

| Concept | Role |
|---|---|
| **ConfigMap** | Stores non-sensitive configuration, separate from the image. |
| **Secret** | Stores sensitive data (base64-encoded, which is not encryption). |
| **`env` + `secretKeyRef`** | Picks variables one by one and gives them the wanted name. `envFrom` would inject the whole Secret at once. |
| **`subPath`** | Mounts a single file from a volume, without hiding the whole target directory. |
| **PHP-FPM** | Process that runs the PHP code; Nginx forwards `.php` requests to it. |
| **`kubectl cp ... -c`** | Copies a file into a specific container of a multi-container Pod. |

## Example and Counter-Example

| ✅ Good example | ❌ Counter-example | Consequence |
|---|---|---|
| Create the Secret before the Deployment | Apply the Deployment first | `CreateContainerConfigError` |
| `getenv('MYSQL_USER')` in `index.php` | Literal username value | Credentials exposed in the code |
| `kubectl cp ... -c web-container` to `/app/index.php` | Copy without `-c`, or to another directory | File missing from the right container or directory |
| Re-read `kubectl get pods` before copying | Reuse an old Pod name | `pod not found` if the Pod was recreated |
| `subPath: php.ini` | `mountPath` without `subPath` | A `php.ini` directory is created, configuration ignored |
| `env` + `secretKeyRef` | `envFrom` | Variable names would be the Secret's key names |
| `MYSQL_HOST=127.0.0.1` | `MYSQL_HOST=localhost` with `mysqli` | Unix socket attempt: `No such file or directory` |
| `replicas: 1` | `replicas: 2` | Each Pod would have its own empty database and its own `index.php` |

## Limitations to Know

- **The copied file is not persistent**: if the Pod is recreated, `index.php` is gone and must be copied again. In production, the code is baked into the image.
- **No volume for MySQL**: data is lost with the Pod. In production, use a `PersistentVolumeClaim`, and run the database in its own Deployment or StatefulSet.
- **`subPath` and updates**: a ConfigMap mounted with `subPath` is not updated automatically. Restart the Pod (`kubectl rollout restart deployment/lemp-app`).
- **MySQL 5.6 is end-of-life**: avoid it in production.

## Cleanup

```bash
kubectl delete -f lemp.yaml
kubectl delete secret db-credentials
```
