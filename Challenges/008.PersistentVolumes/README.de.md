# Persistenter Speicher in Kubernetes: PersistentVolume, PersistentVolumeClaim, Pod und Service

🌍 [Français](README.fr.md) · [English](README.en.md)

## Kontext

Ein DevOps-Team bereitet eine Vorlage für die Bereitstellung einer Webanwendung vor, deren **Code** auf einem persistenten Volume liegen muss. Wird der Pod gelöscht oder neu erstellt, bleiben die Dateien auf dem Volume erhalten. Das ist nützlich für alles, was den Pod überleben soll: statische Websites, Uploads, Anwendungsdaten.

Dieses README verwendet ein **generisches Beispiel**: Namen, Pfad und Größen können durch eigene ersetzt werden.

## Ziele

- Ein `PersistentVolume` `pv-demo` erstellen: Klasse `manual`, Kapazität `2Gi`, Modus `ReadWriteOnce`, Typ `hostPath`, Pfad `/mnt/data`.
- Einen `PersistentVolumeClaim` `pvc-demo` erstellen: Klasse `manual`, Anforderung `2Gi`, Modus `ReadWriteOnce`.
- Einen Pod `web-pod` mit einem Container `web` (Image `httpd:2.4`) erstellen, der den PVC im Document-Root des Webservers einhängt.
- Einen `NodePort`-Service `web-svc` (nodePort `30300`) erstellen, um den Webserver bereitzustellen.

## Die drei Speicher-Objekte

| Objekt | Aufgabe | Analogie |
|---|---|---|
| **PersistentVolume (PV)** | Der tatsächliche Speicher, vom Administrator deklariert (hier ein Verzeichnis auf dem Knoten) | Ein vom Unternehmen gemieteter Lagerraum |
| **PersistentVolumeClaim (PVC)** | Die Speicheranforderung der Anwendung | Eine Reservierungsanfrage: „Ich brauche 2 Gi“ |
| **Pod** | Hängt den PVC in einen Container ein | Der Mitarbeiter, der im reservierten Raum arbeitet |

Kubernetes verbindet einen PVC mit einem freien PV mit **gleicher `storageClassName`**, **mindestens gleicher Kapazität** und **kompatiblen Zugriffsmodi**. Ein PV gilt clusterweit, ein PVC gehört zu einem Namespace.

## Funktionsweise

```
 Browser ──▶ <Knoten-IP>:30300
                      │
                      ▼
 ┌────────────────────────────────────────┐
 │ Service web-svc                        │
 │ NodePort 30300 → 80                    │
 └────────────────────────────────────────┘
                      ▼
 ┌────────────────────────────────────────┐
 │ Pod web-pod                            │
 │ Mount : /usr/local/apache2/htdocs      │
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
 │ Knoten : /mnt/data                     │
 └────────────────────────────────────────┘
```

## Voraussetzungen

- Ein funktionierender Kubernetes-Cluster.
- `kubectl` mit Zugriff auf den Cluster.

## Manifest

Datei `storage.yaml`:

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

> **Warum `/usr/local/apache2/htdocs`?** Das ist das Document-Root des offiziellen `httpd`-Images. Das Einhängen muss genau dort erfolgen, damit das Volume als Verzeichnis der Website dient.
>
> **Warum ein Label am Pod?** Der Service nutzt es, um den Pod auszuwählen. Ohne Label hätte er kein Ziel.

## Bereitstellung

```bash
kubectl apply -f storage.yaml
```

## Überprüfung

```bash
kubectl get pv pv-demo
kubectl get pvc pvc-demo
kubectl get pod web-pod
kubectl get svc web-svc
kubectl get endpoints web-svc
```

Erwartetes Ergebnis:

- PV und PVC im Status **`Bound`**;
- Pod `1/1 Running`;
- `NodePort`-Service mit `80:30300/TCP`;
- eine IP-Adresse in den Endpoints.

> Zeigt die Seite „403 Forbidden“ oder einen leeren Index, ist das normal: Das Verzeichnis ist leer, und das Einhängen auf `htdocs` verdeckt die Standardseite des Images. Lege einfach eine `index.html` dort ab.

## Wo der Inhalt des Volumes liegt

Mit `hostPath` liegt der Inhalt im Verzeichnis `/mnt/data` **im Dateisystem des Knotens, auf dem der Pod läuft**. Er liegt weder im Pod noch im PV (das nur eine Deklaration ist).

```bash
# 1. Knoten des Pods finden (Spalte NODE)
kubectl get pod web-pod -o wide

# 2a. Inhalt aus dem Pod ansehen (gleicher Inhalt wie auf dem Knoten)
kubectl exec web-pod -- ls -la /usr/local/apache2/htdocs

# 2b. Inhalt vom Knoten aus ansehen, ohne SSH
kubectl debug node/<Knotenname> -it --image=busybox
ls -la /host/mnt/data

# 2c. Oder per SSH auf dem Knoten
ssh <Knotenname>
ls -la /mnt/data
```

> **`ls -la` zeigt alle Dateien, auch versteckte.** Eine Ausgabe, die nur `.` und `..` zeigt, bedeutet, dass das Verzeichnis leer ist.

Um das Volume zu füllen:

```bash
kubectl exec web-pod -- sh -c 'echo "Hello from PV" > /usr/local/apache2/htdocs/index.html'
curl http://<Knoten-IP>:30300
```

## Zentrale Konzepte

| Konzept | Aufgabe |
|---|---|
| **StorageClass `manual`** | Einfaches Label, das ein von Hand erstelltes PV mit einem PVC verbindet; keine automatische Bereitstellung. |
| **`ReadWriteOnce`** | Das Volume kann von einem einzigen Knoten gleichzeitig lesend und schreibend eingehängt werden. |
| **`hostPath`** | Nutzt ein Verzeichnis des Knotens als Speicher. Geeignet für Tests und Ein-Knoten-Cluster. |
| **`claimName`** | Name des **PVC** (nicht des PV), den der Pod verwendet. |

## Beispiel und Gegenbeispiel

| ✅ Gutes Beispiel | ❌ Gegenbeispiel | Folge |
|---|---|---|
| Gleiche `storageClassName: manual` bei PV und PVC | Unterschiedliche oder fehlende Klasse auf einer Seite | PVC bleibt `Pending`, nie gebunden |
| PVC fordert `2Gi` für ein PV mit `2Gi` | PVC fordert mehr als das PV (`5Gi`) | PVC `Pending`: kein ausreichend großes PV |
| Identische `accessModes` auf beiden Seiten | Inkompatible Modi | PVC `Pending` |
| `claimName: pvc-demo` (Name des **PVC**) | `claimName: pv-demo` (Name des PV) | Pod `Pending`: `persistentvolumeclaim not found` |
| `mountPath: /usr/local/apache2/htdocs` | `/var/www/html` (Apache-Root unter Debian/Ubuntu) | Falsches Verzeichnis für dieses Image: Das Volume wird nicht ausgeliefert |
| Label am Pod + identischer `selector` im Service | Pod ohne Label | Leere Endpoints, kein Zugriff auf Port 30300 |
| Dateien auf dem Knoten des Pods suchen | Auf einer anderen Maschine suchen | Verzeichnis fehlt oder ist leer |

> **Diagnose**: Bleibt der Pod `Pending`, führe `kubectl describe pod web-pod` aus (Abschnitt `Events`). Liegt es am PVC, nutze `kubectl describe pvc pvc-demo`.

## Zu beachtende Einschränkungen

- **`hostPath` ist an einen Knoten gebunden**: In einem Mehrknoten-Cluster hat jeder Knoten sein eigenes `/mnt/data`. Wird der Pod auf einem anderen Knoten neu erstellt, findet er seine Dateien nicht.
- **Reclaim-Policy**: Bei einem von Hand erstellten PV ist der Standard `Retain`. Nach dem Löschen des PVC wechselt das PV in `Released` und kann nicht unverändert wiederverwendet werden.
- **Sicherheit**: `hostPath` gewährt Zugriff auf das Dateisystem des Knotens, was in Produktion riskant ist. Besser ist Netzwerkspeicher (NFS, Cloud-Disk) mit dynamischer StorageClass.

## Aufräumen

```bash
kubectl delete -f storage.yaml
```

Die Dateien in `/mnt/data` bleiben auf dem Knoten: Das ist der Sinn eines persistenten Volumes. Lösche sie bei Bedarf von Hand.
