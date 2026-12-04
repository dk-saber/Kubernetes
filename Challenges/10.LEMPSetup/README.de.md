# LEMP-Stack (Nginx, PHP-FPM, MySQL) auf Kubernetes bereitstellen

🌍 [Français](README.fr.md) · [English](README.en.md)

## Kontext

Ein DevOps-Team möchte eine Website online stellen, mit **Nginx** als Webserver, **PHP-FPM** zur Ausführung des PHP-Codes und **MySQL** als Datenbank. Code, Konfiguration und Geheimnisse sind getrennt: Die PHP-Konfiguration stammt aus einer **ConfigMap**, die Datenbank-Zugangsdaten aus einem **Secret**, und nichts Sensibles steht fest im Code oder in den Manifesten.

Dieses README verwendet ein **generisches Beispiel**: Namen, Ports und Werte können durch eigene ersetzt werden.

## Ziele

- Ein Secret `db-credentials` mit den MySQL-Zugangsdaten erstellen.
- Eine ConfigMap `php-settings` mit `variables_order = "EGPCS"` für `php.ini` erstellen.
- Ein Deployment `lemp-app` mit zwei Containern erstellen:
  - `web-container`: Image `webdevops/php-nginx:alpine-3-php7`, ConfigMap eingehängt unter `/opt/docker/etc/php/php.ini`;
  - `db-container`: Image `mysql:5.6`.
- Die Variablen `MYSQL_ROOT_PASSWORD`, `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD` und `MYSQL_HOST` aus dem Secret über das Feld `env` (nicht `envFrom`) bereitstellen.
- Einen `NodePort`-Service `lemp-web-svc` (nodePort `30400`) und einen Service `lemp-db-svc` (Port `3306`) erstellen.
- Eine Datei `index.php` nach `/app` im Web-Container kopieren, die die Zugangsdaten aus Umgebungsvariablen liest.

## Architektur

```
 Browser ──▶ <Knoten-IP>:30400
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
   Deployment: lemp-app (1 Replika)
```

> **LEMP oder LAMP?** Der Unterschied liegt im Webserver: Nginx bei LEMP, Apache bei LAMP. Hier enthält das Image `webdevops/php-nginx` Nginx **und** PHP-FPM im selben Container: Nginx leitet `.php`-Anfragen an PHP-FPM weiter, das den Code ausführt.

## Voraussetzungen

- Ein funktionierender Kubernetes-Cluster.
- `kubectl` mit Zugriff auf den Cluster.
- Eine Test-Datei `index.php` (siehe Schritt 3).

## Schritt 1: Secret erstellen

Secrets müssen **vor** dem Deployment existieren, sonst bleibt der Pod in `CreateContainerConfigError`. Ersetze die Werte in spitzen Klammern durch deine eigenen und schreibe sie niemals in eine versionierte Datei.

```bash
kubectl create secret generic db-credentials \
  --from-literal=root-password='<ROOT_PASSWORT>' \
  --from-literal=database='appdb' \
  --from-literal=username='appuser' \
  --from-literal=password='<BENUTZER_PASSWORT>' \
  --from-literal=host='127.0.0.1'
```

> **Warum `127.0.0.1` und nicht `localhost`?** Beide Container teilen sich das Netzwerk des Pods und erreichen sich daher lokal. Mit `mysqli` verlangt der Wert `localhost` jedoch eine Unix-Socket-Verbindung, die im Web-Container nicht existiert. `127.0.0.1` erzwingt eine TCP-Verbindung.

## Schritt 2: Manifest

Datei `lemp.yaml`:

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

Warte, bis der Pod `2/2 Running` ist (`Ctrl+C`, um den `-w`-Modus zu verlassen).

> **Hinweis**: Das `mysql`-Image verwendet `MYSQL_HOST` nicht. Diese Variable erhält nur der Web-Container, der sie für die Verbindung braucht.

## Schritt 3: `index.php` schreiben

Schreibe die Datei **vollständig** neu: Die Zugangsdaten werden mit `getenv()` gelesen und niemals fest eingetragen.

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

## Schritt 4: Datei in den Web-Container kopieren

Der Name eines von einem Deployment verwalteten Pods enthält ein **zufälliges Suffix** und ändert sich bei jeder Neuerstellung. Lies ihn daher vor dem Kopieren aus:

```bash
kubectl get pods -l app=lemp-app
```

Kopiere die Datei dann mit dem angezeigten Namen (der Name unten ist ein Beispiel, das du ersetzen musst) und der Option `-c`, um den richtigen Container anzusprechen:

```bash
kubectl cp ./index.php \
  lemp-app-xxxxxxxxx-yyyyy:/app/index.php \
  -c web-container
```

Automatische Variante, bei der du den Namen nicht abtippen musst:

```bash
POD=$(kubectl get pod -l app=lemp-app -o jsonpath='{.items[0].metadata.name}')
kubectl cp ./index.php $POD:/app/index.php -c web-container
```

> Die Variable `$POD` existiert nur in dem Terminal, in dem du sie definiert hast. Wechselst du das Terminal, führe die erste Zeile erneut aus.

Falls `kubectl cp` fehlschlägt (kein `tar` im Image):

```bash
kubectl exec -i $POD -c web-container -- sh -c 'cat > /app/index.php' < ./index.php
```

## Überprüfung

```bash
kubectl get pods -l app=lemp-app
kubectl get svc lemp-web-svc lemp-db-svc

# Die Datei liegt im Container, ohne fest eingetragene Werte
kubectl exec $POD -c web-container -- cat /app/index.php

# Injizierte Variablen (Passwörter maskiert)
kubectl exec $POD -c web-container -- env | grep MYSQL | sed 's/PASSWORD=.*/PASSWORD=***/'

curl http://<Knoten-IP>:30400
```

Erwartetes Ergebnis: `Connected successfully`.

> **Geduld**: MySQL 5.6 braucht etwa 30 Sekunden, um seine Datenbank zu initialisieren. In dieser Zeit zeigt die Seite einen Verbindungsfehler, obwohl alles in Ordnung ist. Teste nach einer Minute erneut.

## Zentrale Konzepte

| Konzept | Aufgabe |
|---|---|
| **ConfigMap** | Speichert unkritische Konfiguration getrennt vom Image. |
| **Secret** | Speichert sensible Daten (Base64-kodiert, was keine Verschlüsselung ist). |
| **`env` + `secretKeyRef`** | Wählt Variablen einzeln aus und vergibt den gewünschten Namen. `envFrom` würde das ganze Secret auf einmal einfügen. |
| **`subPath`** | Hängt eine einzelne Datei eines Volumes ein, ohne das gesamte Zielverzeichnis zu verdecken. |
| **PHP-FPM** | Prozess, der den PHP-Code ausführt; Nginx leitet `.php`-Anfragen an ihn weiter. |
| **`kubectl cp ... -c`** | Kopiert eine Datei in einen bestimmten Container eines Pods mit mehreren Containern. |

## Beispiel und Gegenbeispiel

| ✅ Gutes Beispiel | ❌ Gegenbeispiel | Folge |
|---|---|---|
| Secret vor dem Deployment erstellen | Zuerst das Deployment anwenden | `CreateContainerConfigError` |
| `getenv('MYSQL_USER')` in `index.php` | Fest eingetragener Benutzername | Zugangsdaten im Code offengelegt |
| `kubectl cp ... -c web-container` nach `/app/index.php` | Kopieren ohne `-c` oder in ein anderes Verzeichnis | Datei fehlt im richtigen Container oder Verzeichnis |
| Vor dem Kopieren `kubectl get pods` erneut lesen | Alten Pod-Namen wiederverwenden | `pod not found`, falls der Pod neu erstellt wurde |
| `subPath: php.ini` | `mountPath` ohne `subPath` | Ein Verzeichnis `php.ini` entsteht, Konfiguration ignoriert |
| `env` + `secretKeyRef` | `envFrom` | Die Variablennamen wären die Schlüsselnamen des Secrets |
| `MYSQL_HOST=127.0.0.1` | `MYSQL_HOST=localhost` mit `mysqli` | Unix-Socket-Versuch: `No such file or directory` |
| `replicas: 1` | `replicas: 2` | Jeder Pod hätte seine eigene leere Datenbank und sein eigenes `index.php` |

## Zu beachtende Einschränkungen

- **Die kopierte Datei ist nicht persistent**: Wird der Pod neu erstellt, ist `index.php` weg und muss erneut kopiert werden. In Produktion ist der Code im Image enthalten.
- **Kein Volume für MySQL**: Die Daten gehen mit dem Pod verloren. In Produktion nutzt man einen `PersistentVolumeClaim`, und die Datenbank läuft in einem eigenen Deployment oder StatefulSet.
- **`subPath` und Updates**: Eine mit `subPath` eingehängte ConfigMap wird nicht automatisch aktualisiert. Der Pod muss neu gestartet werden (`kubectl rollout restart deployment/lemp-app`).
- **MySQL 5.6 ist am Lebensende**: In Produktion vermeiden.

## Aufräumen

```bash
kubectl delete -f lemp.yaml
kubectl delete secret db-credentials
```
