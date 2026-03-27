# util-draw

> Boîte à outils open source pour créer rapidement des diagrammes d'architecture — orientée DevOps & infrastructure.

L'objectif de ce repo est de centraliser les meilleurs outils **diagram-as-code** et GUI pour :

- **Onboarder** rapidement un nouveau DevOps sur une infrastructure existante
- **Documenter** les composants (Kubernetes, CI/CD, base de données, réseau, services cloud)
- **Maintenir** des diagrammes versionnés dans Git, à côté du code

---

## Table des matières

- [Pourquoi diagram-as-code ?](#pourquoi-diagram-as-code-)
- [Comparatif rapide](#comparatif-rapide)
- [Outils — Diagram as Code](#outils--diagram-as-code)
  - [Mermaid](#1-mermaid)
  - [D2](#2-d2)
  - [Diagrams (Python)](#3-diagrams-python--mingrammer)
  - [PlantUML](#4-plantuml)
  - [Structurizr DSL (C4 Model)](#5-structurizr-dsl--c4-model)
  - [Kroki](#6-kroki)
- [Outils — GUI & Visuel](#outils--gui--visuel)
  - [draw.io / diagrams.net](#7-drawio--diagramsnet)
  - [Excalidraw](#8-excalidraw)
- [Outils — Auto-génération depuis Kubernetes](#outils--auto-génération-depuis-kubernetes)
  - [KubeDiagrams](#9-kubediagrams)
  - [k8sviz](#10-k8sviz)
- [Recommandations par cas d'usage](#recommandations-par-cas-dusage)
- [Snippets & exemples](#snippets--exemples)

---

## Pourquoi diagram-as-code ?

| Approche | Avantage |
|---|---|
| **Diagram as Code** | Versionnable Git, diffable, générable en CI/CD, pas de dépendance GUI |
| **GUI (draw.io, Excalidraw)** | Itération rapide, collaboratif, idéal pour les premières ébauches |
| **Auto-génération (KubeDiagrams)** | Diagramme exact à partir des manifests réels — zéro dérive |

La règle d'or : **ébauche en GUI → formalise en code → génère en CI**.

---

## Comparatif rapide

| Outil | Type | Langage | Rendu | Stars GitHub | Idéal pour |
|---|---|---|---|---|---|
| [Mermaid](https://mermaid.js.org) | Code | DSL Markdown | SVG/PNG | 75k+ | Docs, README, flowcharts, séquences |
| [D2](https://d2lang.com) | Code | D2 | SVG | 20k+ | Archi infra complexe, style moderne |
| [Diagrams](https://diagrams.mingrammer.com) | Code | Python | PNG | 40k+ | Cloud infra (AWS/GCP/Azure/K8s) |
| [PlantUML](https://plantuml.com) | Code | DSL | PNG/SVG | 10k+ | UML, séquence, composants |
| [Structurizr](https://structurizr.com) | Code | DSL | SVG interactif | 3k+ | C4 Model, architecture système |
| [Kroki](https://kroki.io) | Méta-service | Multi | PNG/SVG | 3k+ | Unifier plusieurs moteurs via API |
| [draw.io](https://app.diagrams.net) | GUI | XML | SVG/PNG | 40k+ | Diagrammes rapides, all-in-one |
| [Excalidraw](https://excalidraw.com) | GUI | JSON | PNG/SVG | 90k+ | Whiteboard collaboratif, croquis |
| [KubeDiagrams](https://github.com/fchastanet/kubetools) | Auto-gen | Python/YAML | PNG | — | Générer depuis manifests K8s |
| [k8sviz](https://github.com/mkimuram/k8sviz) | Auto-gen | Go | PNG | — | Visualisation cluster live |

---

## Outils — Diagram as Code

### 1. Mermaid

> **Le plus universel** — rendu natif dans GitHub, GitLab, Notion, Confluence.

- 🔗 [mermaid.js.org](https://mermaid.js.org) · [GitHub](https://github.com/mermaid-js/mermaid)
- 📄 Licence : MIT
- ✅ Intégré nativement dans les README GitHub (code block ` ```mermaid `)
- ✅ Supporte : flowchart, sequence, Gantt, C4, gitGraph, architecture

**Exemple — Infra K8s simplifiée :**

```mermaid
graph TD
    Ingress[Ingress NGINX] --> SvcA[Service A :8080]
    Ingress --> SvcB[Service B :9090]
    SvcA --> PodA1[Pod A-1]
    SvcA --> PodA2[Pod A-2]
    SvcB --> PodB1[Pod B-1]
    PodA1 --> DB[(PostgreSQL)]
    PodB1 --> Cache[(Redis)]
    ArgoCD[ArgoCD] -.->|GitOps sync| SvcA
    ArgoCD -.->|GitOps sync| SvcB
```

**Exemple — Séquence déploiement CI/CD :**

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant GH as GitHub
    participant CI as GitHub Actions
    participant Argo as ArgoCD
    participant K8s as Kubernetes

    Dev->>GH: git push
    GH->>CI: trigger pipeline
    CI->>CI: build & test
    CI->>GH: push image to registry
    GH->>Argo: detect new tag in Helm chart
    Argo->>K8s: apply manifests
    K8s-->>Argo: rollout status
```

**Installation :**
```bash
# CLI local
npm install -g @mermaid-js/mermaid-cli
mmdc -i diagram.mmd -o output.svg

# Via Docker
docker run --rm -v $(pwd):/data minlag/mermaid-js mmdc -i /data/diagram.mmd -o /data/output.svg
```

---

### 2. D2

> **Le plus moderne et lisible** — syntaxe épurée, rendu soigné, support containers natif (parfait K8s/microservices).

- 🔗 [d2lang.com](https://d2lang.com) · [GitHub](https://github.com/terrastruct/d2)
- 📄 Licence : Mozilla Public License 2.0
- ✅ Autoformat intégré (`d2 fmt`)
- ✅ Supporte : containers imbriqués, thèmes, tooltips, liens, shapes personnalisés
- ✅ Extensions VSCode & Vim officielles

**Exemple — Stack microservices :**

```d2
direction: right

gateway: API Gateway {
  shape: rectangle
}

services: Services {
  auth: Auth Service
  api: Core API
  notif: Notification Service
}

data: Data Layer {
  pg: PostgreSQL {shape: cylinder}
  redis: Redis {shape: cylinder}
  kafka: Kafka {shape: queue}
}

gateway -> services.auth
gateway -> services.api
services.api -> data.pg
services.api -> data.redis
services.api -> data.kafka
services.notif <- data.kafka
```

**Installation :**
```bash
# macOS
brew install d2

# Linux / script universel
curl -fsSL https://d2lang.com/install.sh | sh

# Rendu
d2 --watch diagram.d2 output.svg
```

---

### 3. Diagrams (Python / Mingrammer)

> **Le plus puissant pour le cloud** — icônes officielles AWS, GCP, Azure, K8s, Alibaba, Oracle intégrées.

- 🔗 [diagrams.mingrammer.com](https://diagrams.mingrammer.com) · [GitHub](https://github.com/mingrammer/diagrams)
- 📄 Licence : MIT
- ✅ Génère des PNG/SVG depuis du code Python pur
- ✅ Icônes officielles AWS, GCP, Azure, Kubernetes, Alibaba, Oracle, generic
- ✅ Intégrable dans les pipelines CI/CD

**Exemple — Infrastructure Kubernetes sur GCP :**

```python
from diagrams import Diagram, Cluster, Edge
from diagrams.gcp.compute import GKE
from diagrams.k8s.compute import Pod, Deployment
from diagrams.k8s.network import Ingress, Service
from diagrams.k8s.storage import PersistentVolumeClaim
from diagrams.onprem.database import PostgreSQL
from diagrams.onprem.queue import Kafka

with Diagram("Infrastructure K8s", show=False, direction="TB"):
    ingress = Ingress("nginx-ingress")

    with Cluster("Namespace: app"):
        svc = Service("svc-api")
        deploy = Deployment("deploy-api")
        pods = [Pod("pod-1"), Pod("pod-2"), Pod("pod-3")]

    with Cluster("Namespace: data"):
        db = PostgreSQL("PostgreSQL")
        queue = Kafka("Kafka")
        pvc = PersistentVolumeClaim("PVC")

    ingress >> svc >> deploy >> pods
    pods >> Edge(label="R/W") >> db
    pods >> Edge(label="produce") >> queue
    db - pvc
```

**Installation :**
```bash
pip install diagrams

# Dépendance système (rendu graphviz)
brew install graphviz          # macOS
sudo apt install graphviz      # Debian/Ubuntu

python diagram.py              # génère diagram.png
```

---

### 4. PlantUML

> **Le plus mature** — syntaxe éprouvée, large support dans les wikis Confluence/Jira, parfait pour UML et séquences détaillées.

- 🔗 [plantuml.com](https://plantuml.com) · [GitHub](https://github.com/plantuml/plantuml)
- 📄 Licence : GPL
- ✅ Supporte : séquence, composant, déploiement, activité, état, C4
- ✅ Plugins natifs Confluence, IntelliJ, VSCode

**Exemple — Diagramme de déploiement :**

```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Deployment.puml

Deployment_Node(k8s, "Kubernetes Cluster") {
  Deployment_Node(ns_app, "Namespace: app") {
    Container(api, "API Service", "Spring Boot", "Expose REST endpoints")
    Container(worker, "Worker", "Java", "Process async jobs")
  }
  Deployment_Node(ns_data, "Namespace: data") {
    ContainerDb(pg, "PostgreSQL", "Database", "Persistent storage")
    Container(kafka, "Kafka", "Message Broker", "Event streaming")
  }
}

Rel(api, pg, "reads/writes", "JDBC")
Rel(api, kafka, "publishes", "Kafka client")
Rel(worker, kafka, "consumes", "Kafka client")

@enduml
```

**Installation :**
```bash
# Via Docker (aucune dépendance Java locale)
docker run --rm -v $(pwd):/work plantuml/plantuml -tsvg /work/diagram.puml

# CLI (nécessite Java)
java -jar plantuml.jar diagram.puml
```

---

### 5. Structurizr DSL — C4 Model

> **Le plus structuré** — modèle C4 (Context → Container → Component → Code), diagrammes interactifs, exportables, un seul modèle = plusieurs vues.

- 🔗 [structurizr.com](https://structurizr.com) · [GitHub](https://github.com/structurizr)
- 📄 Licence : Apache 2.0 (CLI & Lite)
- ✅ Un modèle → N diagrammes cohérents
- ✅ Diagrammes navigables et zoomables
- ✅ Idéal pour l'onboarding : Context (vue haut niveau) → Container (services) → Component (interne)

**Exemple — Workspace DSL :**

```dsl
workspace "Plateforme Data" "Vue architecture globale" {

  model {
    ops = person "DevOps" "Opère l'infrastructure"
    dev = person "Développeur" "Développe les services"

    platform = softwareSystem "Data Platform" {
      api = container "API Gateway" "NGINX + Spring Cloud Gateway"
      processing = container "Service de traitement" "Spring Boot / Kafka Streams"
      storage = container "Base de données" "PostgreSQL" {
        tags "Database"
      }
      broker = container "Message Broker" "Apache Kafka"
      argocd = container "ArgoCD" "GitOps controller"
    }

    ops -> argocd "Déploie via"
    dev -> api "Appelle"
    api -> processing "Route vers"
    processing -> storage "Persiste dans"
    processing -> broker "Publie dans"
  }

  views {
    systemContext platform "Context" {
      include *
      autolayout lr
    }
    container platform "Containers" {
      include *
      autolayout tb
    }
  }
}
```

**Installation :**
```bash
# Via Docker (Structurizr Lite — interface web locale)
docker run -it --rm -p 8080:8080 \
  -v $(pwd):/usr/local/structurizr \
  structurizr/lite

# Ouvrir http://localhost:8080
```

---

### 6. Kroki

> **Le méta-service** — expose un endpoint HTTP unique pour une vingtaine de moteurs (Mermaid, PlantUML, D2, Graphviz, Ditaa...). Idéal pour une infra de documentation centralisée.

- 🔗 [kroki.io](https://kroki.io) · [GitHub](https://github.com/yuzutech/kroki)
- 📄 Licence : MIT
- ✅ API REST simple : POST le code, recevoir un SVG/PNG
- ✅ Self-hostable via Docker Compose

**Installation self-hosted :**
```bash
# docker-compose.yml
version: "3"
services:
  kroki:
    image: yuzutech/kroki
    ports:
      - "8000:8000"
  mermaid:
    image: yuzutech/kroki-mermaid
  diagramsnet:
    image: yuzutech/kroki-diagramsnet

# Requête exemple
curl -X POST https://localhost:8000/mermaid/svg \
  -H "Content-Type: text/plain" \
  -d "graph LR; A-->B"
```

---

## Outils — GUI & Visuel

### 7. draw.io / diagrams.net

> **Le plus polyvalent en GUI** — gratuit, open source, icônes AWS/Azure/GCP/K8s intégrées, exportable en XML (versionnable Git).

- 🔗 [app.diagrams.net](https://app.diagrams.net) · [GitHub](https://github.com/jgraph/drawio)
- 📄 Licence : Apache 2.0
- ✅ Application desktop disponible (Electron)
- ✅ Fichiers `.drawio` sont du XML → committables dans Git
- ✅ Plugin VSCode officiel
- ✅ Bibliothèques d'icônes : AWS, Azure, GCP, Kubernetes, Cisco, réseau

```bash
# Desktop app
brew install --cask drawio      # macOS
# Linux : télécharger .deb/.AppImage sur https://github.com/jgraph/drawio-desktop/releases
```

---

### 8. Excalidraw

> **Le plus rapide pour les croquis** — whiteboard collaboratif, style "hand-drawn", idéal pour les premières discussions d'architecture.

- 🔗 [excalidraw.com](https://excalidraw.com) · [GitHub](https://github.com/excalidraw/excalidraw)
- 📄 Licence : MIT
- ✅ Bibliothèque de shapes infrastructure/cloud via [excalidraw-libraries](https://libraries.excalidraw.com)
- ✅ Exportable en SVG/PNG
- ✅ Self-hostable

```bash
# Self-hosted via Docker
docker run --rm -p 3000:80 excalidraw/excalidraw:latest
```

---

## Outils — Auto-génération depuis Kubernetes

### 9. KubeDiagrams

> Génère des diagrammes d'architecture directement depuis des **manifests YAML**, des charts **Helm**, ou l'**état réel du cluster**.

- 🔗 [GitHub — philippemerle/KubeDiagrams](https://github.com/philippemerle/KubeDiagrams)
- 📄 Licence : MIT
- ✅ Entrée : manifests YAML, Kustomize, Helm, `kubectl` live
- ✅ Sortie : PNG (via Graphviz/Diagrams Python)

```bash
pip install KubeDiagrams

# Depuis des manifests locaux
kube-diagrams my-deployment.yaml

# Depuis un chart Helm
helm template my-release ./my-chart | kube-diagrams -

# Depuis le cluster live
kubectl get all -n my-namespace -o yaml | kube-diagrams -
```

---

### 10. k8sviz

> Visualise les ressources d'un **namespace Kubernetes live** en se connectant à l'API du cluster.

- 🔗 [GitHub — mkimuram/k8sviz](https://github.com/mkimuram/k8sviz)
- 📄 Licence : Apache 2.0
- ✅ Connexion directe via kubeconfig
- ✅ Génère un PNG par namespace

```bash
# Via Docker (aucune installation Go requise)
docker run --rm \
  -v ~/.kube:/root/.kube \
  -v $(pwd):/out \
  mkimuram/k8sviz:latest \
  -namespace my-namespace \
  -outfile /out/k8s-diagram.png
```

---

## Recommandations par cas d'usage

| Besoin | Outil recommandé |
|---|---|
| Documenter une infra dans un README GitHub | **Mermaid** |
| Diagramme cloud complet (AWS/GCP/K8s) versionné | **Diagrams (Python)** |
| Architecture microservices, style moderne | **D2** |
| Onboarding : vue Context → Container → Component | **Structurizr DSL (C4)** |
| Diagramme de séquence détaillé, CI/CD | **PlantUML** ou **Mermaid** |
| Croquis rapide lors d'une discussion | **Excalidraw** |
| Diagramme visuel complet (drag & drop) | **draw.io** |
| Générer depuis les manifests K8s existants | **KubeDiagrams** |
| Centraliser plusieurs moteurs dans un service | **Kroki** |

---

## Snippets & exemples

Retrouvez des exemples prêts à l'emploi dans le dossier [`examples/`](./examples/) :

```
examples/
├── mermaid/
│   ├── k8s-infra.mmd          # Infra Kubernetes
│   ├── cicd-sequence.mmd      # Pipeline CI/CD
│   └── network-topology.mmd   # Topologie réseau
├── d2/
│   ├── microservices.d2       # Stack microservices
│   └── gitops-flow.d2         # Flux GitOps ArgoCD
├── diagrams-python/
│   ├── gcp-k8s.py             # GCP + K8s
│   └── on-prem-stack.py       # Stack on-premise
├── plantuml/
│   ├── deployment.puml        # Déploiement K8s
│   └── sequence-auth.puml     # Séquence auth JWT
└── structurizr/
    └── workspace.dsl          # C4 model complet
```

---

## Ressources complémentaires

- [Awesome Kubernetes Architecture Diagrams](https://github.com/philippemerle/Awesome-Kubernetes-Architecture-Diagrams) — liste exhaustive d'outils K8s
- [text-to-diagram.com](https://text-to-diagram.com) — comparatif interactif Mermaid / D2 / PlantUML / Graphviz
- [C4 Model](https://c4model.com) — méthode de documentation d'architecture par Simon Brown
- [The Diagrams Guide](https://diagrams.mingrammer.com/docs/guides/diagram) — guide officiel Mingrammer

---

*Maintenu par l'équipe DevOps — contributions bienvenues via PR.*
