# SupplySphere — Enterprise Manufacturing & Supply Chain Platform

SupplySphere is an enterprise-grade procurement, warehouse, inventory, production planning, quality management, dispatch, and finance platform connecting **Procurement Officers**, **Suppliers**, **Warehouse Operators**, **Production Planners**, **Quality Inspectors**, and **Finance Officers**.

---

## 1. Project Objectives
- Manage the end-to-end manufacturing supply chain lifecycle with **PostgreSQL** as the single authoritative system of record.
- Enforce critical business invariants: atomic material reservations (`SELECT ... FOR UPDATE`), idempotent goods receipts, quality-hold dispatch blocking, auditable stock adjustments, and batch traceability.
- Provide explainable **Python FastAPI** Material Requirement Planning (MRP), reorder point calculation, demand forecasting, capacity planning, and operations analytics.

## 2. Features & Core Modules
- **A. Supplier Management**: Onboarding, approval workflow, performance scoring, supplier portal, and communication logs.
- **B. Procurement Management**: Purchase requisitions, PO creation, approval-limit enforcement, and tracking.
- **C. Goods Receipt**: GRN confirmation with `idempotency_key` duplicate prevention, damaged goods handling, and automatic QC holds.
- **D. Inventory Management**: Raw & finished goods balances, immutable `stock_ledger`, auditable adjustments, reorder levels, and low-stock alerts.
- **E. Warehouse Management**: Multi-warehouse bins, material transfers, and barcode/QR lookup.
- **F. Bill of Materials (BOM)**: Versioned BOMs, scrap factors, unit conversions, and circular-dependency validation.
- **G. Production Planning (Python/FastAPI)**: MRP net requirements, reorder points, baseline demand forecast, capacity utilization, and shortage reports.
- **H. Work Order Management**: Approval, atomic reservation, consumption, and output completion.
- **I. Production Batch Management**: Batch creation and raw-material-to-finished-good traceability.
- **J. Quality Management**: Inspection pass/fail/hold and quality release workflow.
- **K. Dispatch Management**: Dispatch planning, tracking numbers, and strict quality-hold blocking.
- **L. Finance Management**: Supplier invoices, PO commitments, payment disbursements, and summaries.

## 3. Technology Stack
- **Frontend**: Next.js (App Router), React, TypeScript, Tailwind CSS, TanStack Query, React Hook Form + Zod, Recharts
- **Core Backend**: Node.js, Express.js, TypeScript, PostgreSQL (`pg`), JWT + Refresh Token Revocation, RBAC, Swagger/OpenAPI
- **Python Microservices**: Python 3.13, FastAPI, Pydantic, SQLAlchemy, psycopg, Alembic, Pytest, HTTPX
- **Database & Cache**: PostgreSQL (primary system of record), Redis + BullMQ (with inline fallback if Redis is not running locally)
- **DevOps & Testing**: Docker, Docker Compose, GitHub Actions, Vitest, Supertest, React Testing Library, Pytest

## 4. System Architecture & Folder Structure
```text
SupplySphere/
├── frontend/                 # Next.js App Router Enterprise UI
├── backend/                  # Express.js Core REST API & Auth
├── python-services/          # FastAPI MRP, Planning & Analytics + .venv
├── database/
│   ├── schema/               # PostgreSQL DDL (001_initial_schema.sql)
│   └── seeds/                # Synthetic seed data (001_seed_data.sql)
├── docs/
│   ├── architecture/         # Mermaid diagrams, governance & incident runbooks
│   └── api/                  # Postman collection
├── reports/                  # SupplySphere_Project_Report.pdf (5-6 pages)
├── docker/                   # Dockerfiles for frontend, backend, python-services
├── .github/workflows/        # GitHub Actions CI/CD pipeline
├── docker-compose.yml
├── .env.example
└── .gitignore
```

## 5. Prerequisites
- **Node.js** 20+ (tested with v24.16.0)
- **Python** 3.10+ (tested with 3.13)
- **PostgreSQL** 15+ (tested with PostgreSQL 19)
- **Redis** 7+ (optional locally; required for full Docker stack)
- **Docker & Docker Compose** (for containerized deployment)

## 6. Environment Variable Configuration
Copy `.env.example` to `.env` and replace all placeholder values:
```bash
cp .env.example .env
```
> **Security Notice**: Never commit `.env` or real credentials to GitHub. Use placeholders such as `YOUR_DATABASE_PASSWORD` and `YOUR_JWT_SECRET_MIN_32_CHARS` in documentation.

## 7. PostgreSQL Database Setup & Migrations
1. Create the database in PostgreSQL:
   ```sql
   CREATE DATABASE supplysphere;
   ```
2. Apply the schema and seed data:
   ```bash
   psql -h localhost -U YOUR_DB_USER -d supplysphere -v ON_ERROR_STOP=1 -f database/schema/001_initial_schema.sql
   psql -h localhost -U YOUR_DB_USER -d supplysphere -v ON_ERROR_STOP=1 -f database/seeds/001_seed_data.sql
   ```
3. Backup & Restore:
   ```bash
   pg_dump -h localhost -U YOUR_DB_USER -Fc supplysphere > supplysphere_backup.dump
   pg_restore -h localhost -U YOUR_DB_USER -d supplysphere --clean --if-exists supplysphere_backup.dump
   ```

## 8. Python Virtual Environment Setup (Mandatory)
```powershell
cd python-services
python -m venv .venv
.venv\Scripts\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```
Start FastAPI service:
```powershell
uvicorn app.main:app --reload --port 8000
```

## 9. Express Backend Setup
```powershell
cd backend
npm install
npm run dev
```
Swagger UI is available at `http://localhost:4000/api-docs`.

## 10. Next.js Frontend Setup
```powershell
cd frontend
npm install
npm run dev
```
Open `http://localhost:3000` in your browser.

## 11. Docker Compose Setup
```bash
docker compose up --build -d
```

## 12. Automated Testing
- **Python FastAPI & PostgreSQL Tests**:
  ```powershell
  cd python-services
  .venv\Scripts\python.exe -m pytest -v
  ```
- **Express Backend & PostgreSQL Integration Tests**:
  ```powershell
  cd backend
  npm test
  ```
- **Next.js Frontend Tests**:
  ```powershell
  cd frontend
  npm test
  ```

## 13. Mocked / Sandbox Integrations
- `POST /api/v1/integrations/supplier-sync` is a **mocked** external supplier API integration (`SUPPLIER_API_MODE=mock`).
- `POST /api/v1/integrations/shipping-quote` is a **sandbox** shipping carrier quote integration (`SHIPPING_PROVIDER_MODE=sandbox`).

## 14. License
MIT License.
