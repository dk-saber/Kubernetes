# Node.js-Anwendung auf Kubernetes bereitstellen

🌍 [Français](README.fr.md) · [English](README.en.md)

## Kontext

Ein Entwicklungsteam hat eine Node.js-Anwendung fertiggestellt und möchte sie auf einem Kubernetes-Cluster bereitstellen. Das DevOps-Team übersetzt diese Anforderungen in Kubernetes-Objekte: ein **Deployment**, um die Anwendung in mehreren Kopien auszuführen, und einen **Service**, um sie von außen erreichbar zu machen.

Dieses README verwendet ein **generisches Beispiel**: Namen, Image und Ports können durch eigene ersetzt werden.

## Ziele

- Ein Deployment `node-app` mit `2` Replikas aus einem Image `my-registry/node-app:1.0` erstellen (durch dein Image ersetzen).
- Einen Service vom Typ `NodePort` namens `node-app-svc` erstellen: `port` `80`, `targetPort` `3000`, `nodePort` `30100`.
- Prüfen, dass alle Pods `Running` sind und die Anwendung antwortet.

## Die drei Ports eines Service

| Port | Wo er liegt | Aufgabe | In diesem Beispiel |
|---|---|---|---|
| `nodePort` | Auf jedem Knoten des Clusters | Eingang von außen (Bereich 30000-32767) | `30100` |
| `port` | Am Service, innerhalb des Clusters | Port, über den andere Pods den Service erreichen | `80` |
| `targetPort` | Am Pod | Port, auf dem die Anwendung tatsächlich lauscht | `3000` |

## Architektur

```
 Client ──▶ <Knoten-IP>:30100   (nodePort)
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
      Deployment: node-app (2 Replikas)
```

## Voraussetzungen

- Ein funktionierender Kubernetes-Cluster.
- `kubectl` mit Zugriff auf den Cluster.
- Ein vom Cluster erreichbares Anwendungs-Image.

## Manifest

Datei `node-app.yaml`:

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

## Bereitstellung

```bash
kubectl apply -f node-app.yaml
kubectl get pods -l app=node-app -w
```

Warte, bis beide Pods `1/1 Running` sind (`Ctrl+C`, um den `-w`-Modus zu verlassen).

## Überprüfung

```bash
kubectl get deployment node-app
kubectl get pods -l app=node-app -o wide
kubectl get svc node-app-svc
kubectl get endpoints node-app-svc
curl http://<Knoten-IP>:30100
```

Erwartetes Ergebnis:

- Deployment `READY 2/2`;
- 2 Pods `Running`;
- `NodePort`-Service mit `80:30100/TCP`;
- 2 IP-Adressen in den Endpoints;
- die Antwort der Anwendung mit `curl` oder im Browser.

## Zentrale Konzepte

| Konzept | Aufgabe |
|---|---|
| **Deployment** | Hält die gewünschte Anzahl Pods aufrecht und erstellt ausgefallene automatisch neu. |
| **Replikas** | Mehrere Kopien der Anwendung: höhere Verfügbarkeit und verteilte Last. |
| **NodePort-Service** | Stabiler Einstiegspunkt, der Anfragen auf die Pods verteilt und auf jedem Knoten einen Port öffnet. |
| **Labels / Selector** | Verbinden den Service mit den Pods: Er leitet an Pods weiter, deren Labels zu seinem `selector` passen. |

## Beispiel und Gegenbeispiel

| ✅ Gutes Beispiel | ❌ Gegenbeispiel | Folge |
|---|---|---|
| `selector` des Service = Pod-Label (`app: node-app`) | Anderes Label bei den Pods | Leere Endpoints: keine Antwort |
| `targetPort` = tatsächlicher Anwendungsport (`3000`) | `targetPort: 80`, obwohl die App auf 3000 lauscht | Verbindung abgelehnt |
| `nodePort` im Bereich 30000-32767 und frei | Ein Port außerhalb des Bereichs oder bereits belegt | Von der API abgelehnt |
| Exakter Image-Name | Tippfehler im Image | `ImagePullBackOff` |
| Vor dem Test auf `Running` warten | Test während `ContainerCreating` | Seite nicht erreichbar, obwohl alles in Ordnung ist |
| `kubectl apply -f` mit festgelegtem nodePort | `kubectl expose` in der Hoffnung, den nodePort festzulegen | Ein zufälliger nodePort wird vergeben |

## Weiterführende Hinweise

- Eine `readinessProbe` hinzufügen: Der Service sendet Traffic nur an wirklich bereite Pods.
- `resources` (Requests/Limits) definieren, damit ein Pod nicht den ganzen Knoten auslastet.
- In Produktion einen Ingress oder LoadBalancer vor den Service setzen.

## Aufräumen

```bash
kubectl delete -f node-app.yaml
```
