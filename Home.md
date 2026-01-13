# cryx - Semantic Cryptocurrency Knowledge Explorer

> **Tags:** project, infoiasi, wade, web

## 📘 Project Overview
**cryx** is a Web Engineering solution developed for the WADe course. It acts as a semantic explorer for cryptocurrency assets, aggregating real-time financial data with static ontological knowledge using **Linked Data** principles.

## 📦 Project Deliverables
The following resources are delivered in accordance with the project assignment:

| Requirement Category | Description & Status | Location / Link |
| :--- | :--- | :--- |
| **1. Application Source** | Fully implemented solution (Backend + Frontend). <br> *Note: Instructions for local deployment/cloud setup included below.* | [📂 Source Code](../) |
| **2. Design Docs** | **C4 Model** (Context & Container Diagrams) and **SOA** Architecture. <br> Describes main modules, data flows, and input/output formats. | [📄 Architecture Diagrams](../blob/main/docs) |
| **3. API Specification** | **OpenAPI 3.0** specification for the REST API. <br> Includes usage examples for `/crypto` and `/ingest` endpoints. | [📄 openapi.yaml](../blob/main/docs/openapi.yaml) |
| **4. Technical Report** | **Scholarly HTML** (min. 10 pages) covering: <br> • Internal data structures & models <br> • API implementation details (REST) <br> • RDF Knowledge Model & Ontology usage <br> • Integration with external sources (CoinMarketCap) & SPARQL Queries <br> • Conformance to **Linked Data principles** | [📄 View Technical Report](../blob/main/docs/ScholarlyDoc.html) |
| **5. User Guide** | **Scholarly HTML** guide including: <br> • Step-by-step usage manual <br> • Screen-captures <br> • **3 Pragmatic Case Studies** | [📄 View User Guide](../blob/main/docs/ScholarlyDoc.html) |
| **6. Video Demo** | (U)HD-quality video demonstration (Duration: 5 minutes). | [🎥 Watch Demo (YouTube/Drive Link)](https://www.youtube.com/watch?v=Jl9hi_hJXNM) |

## 🏗 Architecture & Design

### 🧩 System Architecture (C4 Context)
The solution follows a microservice-oriented architecture backed by a Triple Store:
* **Frontend:** React (Vite) for visualization and user interaction.
* **Backend:** Node.js/Express acting as an API Gateway and SPARQL Client.
* **Data Store:** Apache Jena Fuseki storing the `cryptonto` ontology.
* **Ingestion Worker:** Automated ETL process fetching data from CoinMarketCap and mapping it to RDF.

### 🔄 Data Flows & Linked Data
The application strictly follows **Linked Data** principles:
1.  **URIs as Names:** All assets are identified by unique URIs (e.g., `cryx:Bitcoin`).
2.  **RDF Standards:** Data is stored in Turtle format (`.ttl`) and queried via SPARQL.
3.  **External Links:** The ontology provides properties to link internal assets to external resources (Websites, Whitepapers).

## 📅 Development Progress Log

#### Phase 1: Ontology & Modeling
* **Action:** Defined the domain vocabulary using Protégé.
* **Outcome:** Created `cryptonto.ttl`. Defined classes (`:Coin`, `:Token`, `:CryptoAsset`) and properties (`:hasFounder`, `:usesAlgorithm`).

#### Phase 2: Backend & Logic
* **Action:** Built the Node.js/Express server and the ETL pipeline.
* **Outcome:** The system exposes a REST API (documented in OpenAPI) that transforms live JSON data into RDF triples for the Fuseki store.

#### Phase 3: Frontend & Visualization
* **Action:** Developed the React Single Page Application.
* **Outcome:** Implemented the Dashboard for financial data (Charts) and integrated the **Knowledge Graph** visualizer.

#### Phase 4: Documentation & Specification
* **Action:** Formalized the solution into standard documentation.
* **Outcome:** Generated OpenAPI specs, C4 diagrams, and the Scholarly HTML Technical Report & User Guide.

---

## 🚀 How to Run (Local Deployment)

### Prerequisites
* Node.js >= 18
* Apache Jena Fuseki running on port 3030

### Installation
1. **Backend:**
   ```bash
   cd backend
   npm install
   npm start
   ```
2. **Frontend:**
   ```bash
   cd frontend
   npm install --egacy-peer-deps
   npm run dev
   ```
