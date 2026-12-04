# Déployer une stack LEMP (Nginx, PHP-FPM, MySQL) sur Kubernetes

🌍 [English](README.en.md) · [Deutsch](README.de.md)

## Contexte

Une équipe DevOps souhaite mettre en ligne un site web avec **Nginx** comme serveur web, **PHP-FPM** pour exécuter le code PHP et **MySQL** comme base de données. Le code, la configuration et les secrets sont séparés : la configuration PHP vient d'un **ConfigMap**, les identifiants de la base viennent d'un **Secret**, et rien de sensible n'est écrit en dur dans le code ni dans les manifests.

Ce README utilise un **exemple générique** : les noms, les ports et les valeurs peuvent être remplacés par les tiens.

## Objectifs

- Créer un Secret `db-credentials` contenant les identifiants MySQL.
- Créer un ConfigMap `php-settings` contenant `variables_order = "EGPCS"` pour `php.ini`.
- Créer un Deployment `lemp-app` avec deux conteneurs :
  - `web-container` : image `webdevops/php-nginx:alpine-3-php7`, avec le ConfigMap monté sur `/opt/docker/etc/php/php.ini` ;
  - `db-container` : image `mysql:5.6`.
- Fournir les variables `MYSQL_ROOT_PASSWORD`, `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD` et `MYSQL_HOST` depuis le Secret, avec le champ `env` (pas `envFrom`).
- Créer un Service `NodePort` `lemp-web-svc` (nodePort `30400`) et un Service `lemp-db-svc` (port `3306`).
- Copier un fichier `index.php` dans `/app` du conteneur web, en lisant les identifiants via les variables d'environnement.

## Architecture

```
 Navigateur ──▶ <IP d'un nœud>:30400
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
   Deployment : lemp-app (1 replica)
```

> **LEMP ou LAMP ?** La différence tient au serveur web : Nginx dans LEMP, Apache dans LAMP. Ici, l'image `webdevops/php-nginx` embarque Nginx **et** PHP-FPM dans le même conteneur : Nginx transmet les requêtes `.php` à PHP-FPM, qui exécute le code.

## Prérequis

- Un cluster Kubernetes fonctionnel.
- L'outil `kubectl` configuré pour accéder au cluster.
- Un fichier `index.php` de test (voir l'étape 3).

## Étape 1 : créer le Secret

Les Secrets doivent exister **avant** le Deployment, sinon le Pod reste en `CreateContainerConfigError`. Remplace les valeurs entre chevrons par les tiennes et ne les écris jamais dans un fichier versionné.

```bash
kubectl create secret generic db-credentials \
  --from-literal=root-password='<MOT_DE_PASSE_ROOT>' \
  --from-literal=database='appdb' \
  --from-literal=username='appuser' \
  --from-literal=password='<MOT_DE_PASSE_UTILISATEUR>' \
  --from-literal=host='127.0.0.1'
```

> **Pourquoi `127.0.0.1` et pas `localhost` ?** Les deux conteneurs partagent le réseau du Pod, donc ils se joignent en local. Mais avec `mysqli`, la valeur `localhost` demande une connexion par socket Unix, qui n'existe pas dans le conteneur web. `127.0.0.1` force une connexion TCP.

## Étape 2 : manifest

Fichier `lemp.yaml` :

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

Attends que le Pod soit `2/2 Running` (`Ctrl+C` pour quitter le mode `-w`).

> **Remarque** : l'image `mysql` n'utilise pas `MYSQL_HOST`. Cette variable n'est donnée qu'au conteneur web, qui en a besoin pour se connecter.

## Étape 3 : écrire `index.php`

Réécris le fichier **en entier** : les identifiants sont lus avec `getenv()`, jamais écrits en dur.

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

## Étape 4 : copier le fichier dans le conteneur web

Le nom d'un Pod géré par un Deployment contient un **suffixe aléatoire** et change à chaque recréation. Il faut donc le lire avant de copier :

```bash
kubectl get pods -l app=lemp-app
```

Puis copie le fichier avec le nom affiché (le nom ci-dessous est un exemple à remplacer) et l'option `-c` pour viser le bon conteneur :

```bash
kubectl cp ./index.php \
  lemp-app-xxxxxxxxx-yyyyy:/app/index.php \
  -c web-container
```

Version automatique, qui évite de recopier le nom :

```bash
POD=$(kubectl get pod -l app=lemp-app -o jsonpath='{.items[0].metadata.name}')
kubectl cp ./index.php $POD:/app/index.php -c web-container
```

> La variable `$POD` n'existe que dans le terminal où tu l'as définie. Si tu changes de terminal, relance la première ligne.

Si `kubectl cp` échoue (pas de `tar` dans l'image) :

```bash
kubectl exec -i $POD -c web-container -- sh -c 'cat > /app/index.php' < ./index.php
```

## Vérification

```bash
kubectl get pods -l app=lemp-app
kubectl get svc lemp-web-svc lemp-db-svc

# Le fichier est bien dans le conteneur, sans valeur en dur
kubectl exec $POD -c web-container -- cat /app/index.php

# Variables injectées (mots de passe masqués)
kubectl exec $POD -c web-container -- env | grep MYSQL | sed 's/PASSWORD=.*/PASSWORD=***/'

curl http://<IP-d-un-nœud>:30400
```

Résultat attendu : `Connected successfully`.

> **Patience** : MySQL 5.6 met environ 30 secondes à initialiser sa base. Pendant ce temps, la page affiche une erreur de connexion alors que tout est normal. Relance le test après une minute.

## Concepts clés

| Concept | Rôle |
|---|---|
| **ConfigMap** | Stocke de la configuration non sensible, séparée de l'image. |
| **Secret** | Stocke des données sensibles (encodées en base64, ce qui n'est pas du chiffrement). |
| **`env` + `secretKeyRef`** | Choisit les variables une par une et leur donne le nom voulu. `envFrom` injecterait tout le Secret d'un bloc. |
| **`subPath`** | Monte un seul fichier d'un volume, sans masquer tout le dossier de destination. |
| **PHP-FPM** | Processus qui exécute le code PHP ; Nginx lui transmet les requêtes `.php`. |
| **`kubectl cp ... -c`** | Copie un fichier dans un conteneur précis d'un Pod qui en contient plusieurs. |

## Exemple et contre-exemple

| ✅ Bon exemple | ❌ Contre-exemple | Conséquence |
|---|---|---|
| Créer le Secret avant le Deployment | Appliquer le Deployment d'abord | `CreateContainerConfigError` |
| `getenv('MYSQL_USER')` dans `index.php` | Valeur littérale du nom d'utilisateur | Identifiants exposés dans le code |
| `kubectl cp ... -c web-container` vers `/app/index.php` | Copier sans `-c`, ou vers un autre dossier | Fichier absent du bon conteneur ou du bon dossier |
| Relire `kubectl get pods` avant la copie | Réutiliser un ancien nom de Pod | `pod not found` si le Pod a été recréé |
| `subPath: php.ini` | `mountPath` sans `subPath` | Un dossier `php.ini` est créé, config ignorée |
| `env` + `secretKeyRef` | `envFrom` | Les noms de variables seraient ceux des clés du Secret |
| `MYSQL_HOST=127.0.0.1` | `MYSQL_HOST=localhost` avec `mysqli` | Tentative de socket Unix : `No such file or directory` |
| `replicas: 1` | `replicas: 2` | Chaque Pod aurait sa propre base vide et son propre `index.php` |

## Limites à connaître

- **Le fichier copié n'est pas persistant** : si le Pod est recréé, `index.php` disparaît et il faut le recopier. En production, le code est intégré à l'image.
- **Pas de volume pour MySQL** : les données sont perdues avec le Pod. En production, on utilise un `PersistentVolumeClaim`, et la base vit dans son propre Deployment ou StatefulSet.
- **`subPath` et mises à jour** : un ConfigMap monté avec `subPath` n'est pas mis à jour automatiquement. Il faut redémarrer le Pod (`kubectl rollout restart deployment/lemp-app`).
- **MySQL 5.6 est en fin de vie** : à éviter en production.

## Nettoyage

```bash
kubectl delete -f lemp.yaml
kubectl delete secret db-credentials
```
