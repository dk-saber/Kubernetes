# Pod-Informationen über Umgebungsvariablen bereitstellen (Downward API)

🌍 [Français](README.fr.md) · [English](README.en.md)

## Kontext

Anwendungen müssen oft ihre Laufzeitumgebung kennen: einen Pod-Namen in jeder Logzeile, um die fehlerhafte Instanz zu finden, eine IP, die an ein Service-Discovery-System gemeldet wird, den Knoten für Metriken pro Maschine. Die **Downward API** von Kubernetes stellt dem Container diese Werte beim Start bereit, ohne zusätzlichen Code und ohne Rechte auf die Kubernetes-API.

Dieses README verwendet ein **generisches Beispiel**: Namen und gewählte Felder können durch eigene ersetzt werden.

## Ziele

- Einen Pod `info-pod` mit `restartPolicy: Never` erstellen.
- Einen Container `info-container` (Image `nginx:latest`) mit `command: ["sh", "-c"]` und einem Skript in `args` verwenden, das die Variablen alle 10 Sekunden ausgibt.
- Vier über `fieldRef` gespeiste Umgebungsvariablen definieren:
  - `NODE_NAME` ← `spec.nodeName`
  - `POD_NAME` ← `metadata.name`
  - `POD_NAMESPACE` ← `metadata.namespace`
  - `POD_IP` ← `status.podIP`
- Die Werte mit `printenv` im Pod prüfen.

## Funktionsweise

```
 Pod-Feld               Variable (Container)
 ──────────────────     ────────────────────
 spec.nodeName      ──▶ NODE_NAME
 metadata.name      ──▶ POD_NAME
 metadata.namespace ──▶ POD_NAMESPACE
 status.podIP       ──▶ POD_IP
```

Kubernetes liest diese Felder aus der Pod-Definition und kopiert sie beim Start des Containers in Umgebungsvariablen.

## Voraussetzungen

- Ein funktionierender Kubernetes-Cluster.
- `kubectl` mit Zugriff auf den Cluster.

## Manifest

Datei `info-pod.yaml`:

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

> **Warum `args` mit `- |`?** `command: ["sh", "-c"]` startet eine Shell, und `args` enthält **ein einziges Element**: das ganze Skript. Der `|`-Block von YAML erhält Zeilenumbrüche und Einrückung des Skripts.

## Bereitstellung

```bash
kubectl apply -f info-pod.yaml
kubectl get pod info-pod
```

## Überprüfung

```bash
kubectl exec info-pod -- printenv NODE_NAME POD_NAME POD_NAMESPACE POD_IP
kubectl logs info-pod --tail=5
kubectl get pod info-pod -o wide
```

Erwartetes Ergebnis: vier Werte, in dieser Reihenfolge: Knotenname, `info-pod`, `default` (oder dein Namespace) und eine Pod-IP. Sie müssen mit `kubectl get pod info-pod -o wide` übereinstimmen.

> `printenv NAME` gibt den **Wert** der Variable aus, nicht ihren Namen. Der Pod bleibt `Running`, weil die Schleife nie endet.

## Zentrale Konzepte

| Konzept | Aufgabe |
|---|---|
| **Downward API** | Erlaubt einem Container, Informationen über seinen eigenen Pod zu erfahren. |
| **`fieldRef`** | Kopiert ein Pod-Feld (`fieldPath`) in eine Umgebungsvariable. |
| **`command` + `args`** | `command` startet das Programm (`sh -c`), `args` liefert das Skript. |
| **`restartPolicy: Never`** | Der Pod wird nicht neu gestartet, wenn er stoppt. |

## Gängige `fieldPath`-Werte

| `fieldPath` | Inhalt |
|---|---|
| `metadata.name` | Name des Pods |
| `metadata.namespace` | Namespace des Pods |
| `spec.nodeName` | Name des Knotens, auf dem der Pod läuft |
| `spec.serviceAccountName` | Verwendeter ServiceAccount (standardmäßig `default`) |
| `status.podIP` | IP-Adresse des Pods |
| `status.hostIP` | IP-Adresse des Knotens |

## Beispiel und Gegenbeispiel

| ✅ Gutes Beispiel | ❌ Gegenbeispiel | Folge |
|---|---|---|
| `fieldRef` (großes R) | `fieldref` | Unbekanntes Feld, Manifest abgelehnt: In YAML zählt die Groß-/Kleinschreibung |
| `args` mit `- \|` (mehrzeiliger Block) | Einzeiliges Skript ohne `;` zwischen den Befehlen | Ungültige Shell-Syntax oder verklebte Befehle |
| Einheitliche Einrückung des Skripts unter `- \|` | Mischung aus Leerzeichen und Tabs | Ungültiges YAML |
| `restartPolicy` unter dem Pod-`spec` | Im Container | Unbekanntes Feld, Manifest abgelehnt |
| `printenv POD_NAME`, um eine Variable zu lesen | `echo POD_NAME` | Gibt den Text „POD_NAME“ aus, nicht den Wert |
| Über `fieldRef` gelesener Wert | `POD_NAME: info-pod` fest eingetragen | Falscher Wert, sobald der Pod mit anderem Namen neu erstellt wird |
| `image: nginx:latest` | `image: nginx` ohne Tag | Impliziter Tag, weniger eindeutig |

## Zu beachtende Einschränkungen

- **Variablen werden beim Start des Containers eingefroren.** Ändert sich danach ein Label oder eine Annotation des Pods, ändert sich die Variable nicht. Für sich ändernde Werte nutzt man die Downward API über ein **Volume** (automatisch aktualisierte Dateien).
- **Für Ressourcen** (CPU- oder Speicherlimits) verwendet man `resourceFieldRef` statt `fieldRef`.

## Aufräumen

```bash
kubectl delete -f info-pod.yaml
```

Das Löschen kann etwa dreißig Sekunden dauern: Die als PID 1 laufende Shell ignoriert das Stoppsignal, daher wartet Kubernetes den Ablauf der Karenzzeit ab, bevor es den Stopp erzwingt.
