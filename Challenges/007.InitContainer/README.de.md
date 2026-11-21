# Einen Init-Container zur Vorbereitung einer Anwendung auf Kubernetes nutzen

🌍 [Français](README.fr.md) · [English](README.en.md)

## Kontext

Manche Anwendungen haben Voraussetzungen, die sich nicht ins Image einbauen lassen: eine Konfigurationsdatei erzeugen, warten, bis eine Datenbank erreichbar ist, eine Migration ausführen, Dateien herunterladen, Berechtigungen korrigieren. Das DevOps-Team nutzt dafür **Init-Container**, die diese Aufgaben bei der Bereitstellung erledigen, bevor die Anwendung startet.

Dieses README testet den Mechanismus an einem minimalen Fall: Der Init-Container schreibt eine Willkommensnachricht in eine Datei, danach gibt die Anwendung sie alle 5 Sekunden aus.

Dieses README verwendet ein **generisches Beispiel**: Namen und Nachrichten können durch eigene ersetzt werden.

## Ziele

- Ein Deployment `init-demo` mit `1` Replika und dem Label `app: init-demo` erstellen.
- Einen Init-Container `init-setup` (Image `debian:latest`) hinzufügen, der eine Nachricht nach `/shared/message` schreibt.
- Einen Hauptcontainer `app-main` (Image `debian:latest`) hinzufügen, der diese Datei alle 5 Sekunden liest.
- Ein `emptyDir`-Volume namens `shared-volume` teilen, in beiden Containern unter `/shared` eingehängt.

## Funktionsweise

```
 ① init-setup                   ② app-main
 ┌──────────────────────────┐   ┌──────────────────────────┐
 │ schreibt /shared/message │──▶│ liest /shared/message    │
 │ dann Ende (0)            │   │ alle 5 s                 │
 └─────────────┬────────────┘   └─────────────┬────────────┘
               │ emptyDir : shared-volume     │
               └──────────────────────────────┘
```

Der Init-Container läuft zuerst und muss erfolgreich enden (Exit-Code 0). Erst danach startet Kubernetes den Hauptcontainer. Das Volume gehört zum Pod: Die vom Init-Container geschriebene Datei überlebt dessen Ende.

## Voraussetzungen

- Ein funktionierender Kubernetes-Cluster.
- `kubectl` mit Zugriff auf den Cluster.

## Manifest

Datei `init-demo.yaml`:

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

## Bereitstellung

```bash
kubectl apply -f init-demo.yaml
kubectl get pods -l app=init-demo -w
```

Der Status durchläuft `Init:0/1`, dann `PodInitializing`, dann `Running` mit `1/1` (`Ctrl+C`, um den `-w`-Modus zu verlassen).

## Überprüfung

```bash
kubectl get deployment init-demo
kubectl logs deployment/init-demo -c app-main --tail=3
kubectl describe pod -l app=init-demo | grep -A8 "Init Containers"
```

Erwartetes Ergebnis:

- Deployment `READY 1/1`;
- die Logs des Hauptcontainers wiederholen `Init done - Welcome to Acme Corp`;
- der Init-Container zeigt `State: Terminated`, `Reason: Completed`, `Exit Code: 0`.

> `kubectl logs ... -c init-setup` zeigt nichts an: Die Ausgabe wird in die Datei umgeleitet, nicht auf die Konsole. Das ist normal.

## Zentrale Konzepte

| Konzept | Aufgabe |
|---|---|
| **Init-Container** | Läuft vor den Hauptcontainern und muss erfolgreich enden. Mehrere Init-Container laufen nacheinander. |
| **emptyDir** | Temporäres Volume, das mit dem Pod erstellt, zwischen seinen Containern geteilt und mit ihm gelöscht wird. |
| **Init-Container vs. Sidecar** | Der Init-Container läuft **davor** und **endet**; der Sidecar läuft **parallel** zur Anwendung. |

## Beispiel und Gegenbeispiel

| ✅ Gutes Beispiel | ❌ Gegenbeispiel | Folge |
|---|---|---|
| Der Init-Container **endet** (ein Befehl, dann fertig) | Endlosschleife im Init-Container | Der Pod hängt in `Init:0/1`, die Anwendung startet nie |
| Gleiches Volume und gleicher `mountPath` (`/shared`) in beiden Containern | Anderer Mount-Pfad im Hauptcontainer | `cat: No such file` in Endlosschleife, obwohl der Pod `Running` bleibt |
| `initContainers` auf derselben Ebene wie `containers`, unter dem Template-`spec` | `initContainers` innerhalb von `containers` | Manifest abgelehnt |
| `command` mit 3 Elementen: `["/bin/bash","-c","script"]` | Skript in mehrere Elemente zerlegt | Bash führt nur das erste Wort aus, der Rest wird zu Argumenten |
| `image: debian:latest` | `image: debian` ohne Tag | Impliziter Tag, weniger eindeutig |
| Template-Label = `selector.matchLabels` | Unterschiedliche Werte | Deployment von der API abgelehnt |
| Befehl korrigieren, wenn der Init fehlschlägt | Status `Init:Error` ignorieren | Der Init wird in Schleife wiederholt, die Anwendung startet nie |

> **Diagnose**: Wird der Pod nicht `Running`, prüfe zuerst `kubectl describe pod -l app=init-demo` (Abschnitt `Events`), dann `kubectl logs ... -c init-setup`.

## Praxisbeispiele

- Eine Konfigurationsdatei aus Umgebungsvariablen erzeugen.
- Warten, bis ein Dienst (Datenbank, API) erreichbar ist, bevor gestartet wird.
- Eine Datenbank-Schemamigration ausführen.
- Ressourcen herunterladen oder Volume-Berechtigungen korrigieren (`chown`).

## Aufräumen

```bash
kubectl delete -f init-demo.yaml
```
