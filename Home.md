# cryx - Semantic Cryptocurrency Knowledge Explorer

> **Tags:** project, infoiasi, wade, web

## 📘 Project Overview
**cryx** is a Web Engineering solution developed for the WADe course. It acts as a semantic explorer for cryptocurrency assets, aggregating real-time financial data with static ontological knowledge using **Linked Data** principles.

## 📦 Project Deliverables
All deliverables required by the project assignment are listed and linked below:

| Requirement Category | Specific Deliverable | Location / Link |
| :--- | :--- | :--- |
| **1. Application Source** | Fully implemented solution (Backend + Frontend) | [📂 Source Code](../) |
| **2. Design Docs** | C4 Model (Context & Container Diagrams) |  |
| | General Service-Oriented Architecture & Data Flows |  |
| **3. API Specification** | OpenAPI 3.0 / Swagger Specification for REST API | [📄 openapi.yaml](../blob/main/docs/openapi.yaml) |
| **4. Technical Report** | **Scholarly HTML** (min. 10 pages) covering: <br>• Internal Data Structures <br>• RDF Knowledge Model & Ontology usage <br>• External Data Sources (Wikidata/DBpedia) <br>• SPARQL Queries & Linked Data conformance | [📄 View Technical Report]() |
| **5. User Guide** | Usage manual with screen-captures and 3 case studies. |  |
| **6. Video Demo** | (U)HD-quality video demonstration (5—7 minutes). |  |

## 🏗 Architecture & Progress

### 🧩 System Architecture (Design Docs)
The solution follows a microservice-oriented architecture backed by a Triple Store:
* **Frontend:** React(Vite) for visualization.
* **Backend:** Node.js/Express acting as an API Gateway and SPARQL Client.
* **Data Store:** Apache Jena Fuseki storing the `cryptonto` ontology.
* **Ingestion Worker:** Automated ETL process fetching data from CoinMarketCap.

### 📅 Development Progress Log

#### Phase 1: Ontology & Modeling
* **Action:** Defined the domain vocabulary using Protégé.
* **Outcome:** Created `cryptonto.ttl`. Defined classes (`:Coin`, `:Token`, `:CryptoAsset`) and properties (`:hasFounder`, `:usesAlgorithm`).

#### Phase 2: Backend & Logic
* **Action:** Built the Node.js/Express server and the ETL pipeline.
* **Outcome:** The system can now fetch live JSON data from CoinMarketCap, map it to RDF triples, and insert it into the Fuseki Triple Store.

#### Phase 3: Frontend & Visualization
* **Action:** Developed the React Single Page Application.
* **Outcome:** Implemented the Dashboard for financial data (Charts) and integrated the **Knowledge Graph** visualizer using `react-force-graph`. Connected the UI to the Backend APIs.

#### Phase 4: Documentation & Specification
* **Action:** Formalized the implemented solution into standard documentation.
* **Outcome:**
    * Generated the **OpenAPI 3.0** specification (`openapi.yaml`) based on the existing endpoints.
    * Created **C4 Model** diagrams to document the architecture.
    * Compiled the **Scholarly HTML** technical report and User Guide.