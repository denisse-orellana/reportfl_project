# Interactive Data Reporting Platform (Architecture & Data Pipeline Showcase)

> **Note:** This repository serves as an architectural and technical showcase of a production data product developed for a private organization. Due to confidentiality agreements (NDA), proprietary source code, credentials, and real datasets are omitted.

## 1. Overview & Business Impact

This project is an end-to-end **analytics serving layer** designed to transform raw, externally generated assessment datasets into interactive KPI dashboards, segmented working groups, and automated multi-sheet Excel reports.

* **The Challenge:** Stakeholders needed a secure, self-service way to explore multi-dimensional performance metrics across multiple organizations without relying on manual, static report distribution.
* **The Solution:** Engineered a containerized, cloud-native reporting platform on **Microsoft Azure** powered by a **Python/FastAPI** data processing backend and a **Next.js** interactive frontend.
* **Key Impact:**
  * Reduced report delivery and distribution times by **>50%** *(adjust with your exact metric)*.
  * Enabled **zero-downtime dataset updates** via an API-driven hot-reload mechanism.
  * Eliminated manual filtering errors by enforcing automated, organization-level access control.

---

## 2. Azure Cloud & Data Architecture

Designed a lightweight, scalable containerized architecture on **Azure** to decouple storage, data processing, and presentation while keeping operational overhead low.

<img src="./img/ARCH ALT 1.png" alt="ARCH_1" width="80%">


### Key Architectural Decisions
* **Azure Container Apps (ACA):** Selected for serverless container orchestration, enabling independent scaling of the frontend and data API without managing underlying Kubernetes infrastructure.
* **Azure File Share (Mounted Volume):** Used as a centralized, persistent storage layer mounted directly into the backend containers, allowing multiple backend replicas to share the same source datasets seamlessly.
* **Secure Asset Delivery (SAS Tokens):** Implemented on-demand, time-limited, read-only Shared Access Signatures (SAS) via the Azure Storage SDK for secure bulk downloads of supporting materials.
* **Containerized Portability:** Full parity between local development (`Docker Compose`) and production (`Azure Container Registry` $\rightarrow$ `ACA`).

---

## 3. Data Engineering & Analytics Highlights

* **In-Memory Caching & Hot-Reload Ingestion:** Built a Singleton data service (`Pandas`) that loads and caches tabular datasets in memory to avoid disk I/O bottlenecks on every request. Exposed a protected ingestion endpoint to upload new datasets and refresh the in-memory cache without restarting containers.
* **Data Quality & Transformation Rules:**
  * Strict filtering of valid records for distribution aggregations (excluding absent or invalid statuses).
  * Defensive `NaN` / null handling across API schemas (`Pydantic`) to prevent broken visualizations.
  * Statistical normalization (calculating the **mode** of evaluation dates per group) to handle inconsistent date entries cleanly.
* **Logical Row-Level Security (RBAC):** Dynamic authorization layer that maps authenticated user emails to permitted organizations, ensuring standard users only query their assigned data while administrators retain global visibility.
* **Automated Multi-Sheet Reporting:** On-the-fly generation of structured Excel workbooks containing summary tables, metric definitions, and dynamic benchmark expectations based on the evaluation period.

---

## 4. Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Data Processing & API** | Python, FastAPI, Pandas, Pydantic |
| **Cloud & Infrastructure** | Microsoft Azure (Container Apps, Container Registry, File Share, Storage SDK), Docker, Docker Compose |
| **Frontend & Visualization** | Next.js, React, TypeScript, Interactive Charts |
| **Security & Auth** | OAuth 2.0, JWT, Role-Based Access Control (RBAC) |

---

## 5. Visual Preview (Mock Data)

*To demonstrate the user experience without exposing confidential data, the screenshots below were generated locally using synthetic datasets.*

<!-- Replace the lines below with your sanitized screenshots stored in an /assets folder -->
* **[Placeholder]** *Distribution Dashboard: Interactive bar charts showing performance tiers across key dimensions.*
* **[Placeholder]** *Course Synthesis & Automated Export: Sortable student-level table with one-click multi-sheet Excel download.*

---

## 6. Future Roadmap (Scalability)
* **Database Migration:** Transition from mounted flat files to a managed relational database (**Azure Database for PostgreSQL**) to support higher concurrency and historical trend analysis.
* **Distributed Caching:** Replace in-memory Singleton caching with **Azure Cache for Redis** with TTL policies for multi-replica consistency.
* **Observability & CI/CD:** Integrate **GitHub Actions** for automated testing/deployment and **Azure Application Insights** for structured logging and latency monitoring.