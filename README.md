# Interactive Reading-Fluency Reporting Platform (Architecture & Data Pipeline Showcase)

> **Note:** This repository is an architectural showcase of a reporting platform built for a reading-fluency assessment program. Source code, credentials, student data, school names, and cloud resource identifiers are omitted.

## 1. Overview & Business Impact

This project is an end-to-end **analytics serving layer** designed to transform raw, externally generated assessment datasets into interactive KPI dashboards, segmented working groups, and automated multi-sheet Excel reports.

* **The Challenge:** Stakeholders (Teachers and school leaders) needed to capture and process reading fluency audio and provide self-service access to course-level results across several schools, replacing manually distributed static reports.
* **The Solution:** Engineered a containerized, cloud-native reporting platform platform on **Microsoft Azure** with a **Python/FastAPI** data processing backend (Pandas over Excel datasets) and a **Next.js 15 / React 19** interactive frontend, with login through **Clerk**.
* **Key Outcomes:**
  * Reduced report delivery and distribution times by **>50%**.
  * Enabled **zero-downtime dataset updates** via an API-driven hot-reload mechanism.
  * Eliminated manual filtering errors by enforcing automated, organization-level access control.
  * Access by school: each user sees the schools assigned to their email; administrators see all schools and courses.
  * Per-course results: distribution charts, work groups with downloadable resources, a student-level table, and a multi-sheet Excel export.
  * Data refresh through an upload endpoint that reloads the datasets in memory, without rebuilding or restarting containers.
  * Sized for about 35 students per course and several schools in parallel (design target: 50 concurrent users per minute).

---

## 2. Azure Cloud & Data Architecture

Designed a lightweight, scalable containerized architecture on **Azure** to decouple storage, data processing, and presentation while keeping operational overhead low.

![ARCH_1](./img/ARCH%20ALT%201.png)

### Key Architectural Decisions
* **Azure Container Apps (ACA):** Selected for serverless container orchestration, enabling independent scaling of the frontend and data API without managing underlying Kubernetes infrastructure.
* **Azure File Share (Mounted Volume):** Used as a centralized, persistent storage layer mounted directly into the backend containers, allowing multiple backend replicas to share the same source datasets seamlessly.
* **Secure Asset Delivery (SAS Tokens):** Implemented on-demand, time-limited, read-only Shared Access Signatures (SAS) via the Azure Storage SDK for secure bulk downloads of supporting materials.
* **Containerized Portability:** Full parity between local development (`Docker Compose`) and production (`Azure Container Registry` $\rightarrow$ `ACA`).

---

## 3. Data Engineering & Analytics Highlights

* **In-Memory Caching & Hot-Reload Ingestion:** A singleton service (`ExcelService`, Pandas) loads both Excel datasets once and serves every request from memory. An upload endpoint saves a new results file and reloads both datasets without restarting the container.
* **Data Quality & Transformation Rules:**
  * Distribution charts count only students with status "Evaluado"; non-evaluated students stay in the table with their metrics returned as `null`.
  * Null-safe response schemas (`Pydantic`) so missing names or metrics render as placeholders instead of breaking charts.
  * The application date is the **mode** of the course's evaluation dates, which absorbs inconsistent entries.
  * Expected levels come from the dataset when present, with a static fallback table otherwise.
* **Server-Side Access Control:** The user's email is matched exactly against the access workbook. Administrators see all schools and courses; other users see only courses in their assigned schools. Results endpoints return `403` for any school outside that list.
* **Build-Time Content Generation:** A `prebuild` script converts the work-group texts spreadsheet into typed TypeScript constants, so content edits do not require code changes.
* **Automated Multi-Sheet Reporting:** Excel export of each course with three sheets: results summary, level definitions, and expected levels with semester-specific notes.

---

## 4. Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Data Processing & API** | Python 3.12, FastAPI, Pandas, openpyxl, Pydantic, PyJWT |
| **Cloud & Infrastructure** | Microsoft Azure (Container Apps, Container Registry, File Share, Storage SDK), Docker, Docker Compose |
| **Frontend & Visualization** | Next.js 15, React 19, TypeScript, Tailwind CSS, Recharts, ExcelJS, jsPDF |
| **Security & Auth** | Clerk (email login), JWT (HS256), server-side role-based access by school |
| **Testing** | Backend test suites for endpoints, auth, and services; Jest + Testing Library for the frontend |

---

## 5. Visual Preview (Mock Data)

*To demonstrate the user experience without exposing confidential data, the screenshots below were generated locally using synthetic datasets.*

<!-- Replace the lines below with your sanitized screenshots stored in an /assets folder -->
* **[Placeholder]** *Distribution Dashboard: Interactive bar charts showing performance tiers across key dimensions.*
* **[Placeholder]** *Course Synthesis & Automated Export: Sortable student-level table with one-click multi-sheet Excel download.*

---

## 6. Future Roadmap (Scalability)
* **Database Migration:** Move from Excel files to a managed relational database (**Azure Database for PostgreSQL**) to support more schools and historical trend analysis.
* **Multi-Replica Cache Consistency:** Each backend instance caches its own data, so a reload affects only one replica. Options: TTL-based refresh or a shared cache such as **Azure Cache for Redis**.
* **Security Hardening:** Require authentication on every data and resource endpoint, verify identity on the server, and validate resource-path inputs.
