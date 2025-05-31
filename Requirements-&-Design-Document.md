# Requirements & Design Document

## 1. Vision & Scope
IE Bank’s account-management portal lets business analysts demo account CRUD flows on an Azure-backed UAT stack mirroring production.  
Release 1 adds a Home page (`/`) and captures the customer’s **country** to support regulatory reporting and marketing analytics.

## 2. Functional Requirements
| ID  | Requirement                                                   | Priority | Acceptance Criteria |
|-----|---------------------------------------------------------------|----------|---------------------|
| FR-1 | `/` shows Home page with **“Open Accounts”** button          | Must | Button routes to `/accounts` client-side (no reload) |
| FR-2 | Account-creation form includes **country** (ISO-3166-2)      | Must | `POST /api/accounts` persists `country`; `GET` returns it |

## 3. Non-Functional Requirements
* Performance: Home < 1 s TTFB in Dev, < 2 s in UAT  
* Security: HTTPS end-to-end, OWASP Top 10 scanner passes  
* Usability: Responsive (≥ 992 px desktop, < 992 px mobile)  
* Reliability: 99 % success rate on UAT workflow runs  
* Observability: App Insights added in Assignment 2  

## 4. Data Model

### Accounts table (after Release 1)

| Column | Type | Constraints / Default | Purpose |
|--------|------|-----------------------|---------|
| id             | INTEGER     | PK auto-increment      | surrogate key |
| name           | VARCHAR(32) | NOT NULL               | account holder |
| account_number | CHAR(20)    | NOT NULL UNIQUE        | random 20-digit value |
| balance        | FLOAT       | NOT NULL, 0            | current balance |
| currency       | CHAR(1)     | NOT NULL, `€`          | symbol |
| **country**    | CHAR(2)     | NOT NULL               | ISO 3166-2 code |
| status         | VARCHAR(10) | NOT NULL, `Active`     | lifecycle |
| created_at     | DATETIME    | NOT NULL, NOW()        | timestamp |

*SQLAlchemy model: `country = db.Column(db.String(2), nullable=False)`.*  
Dev DB is recreated; UAT is provisioned fresh via Bicep.

## 5. API Design

| Route | Verb | Purpose | Request JSON | Response 200/201 |
|-------|------|---------|--------------|------------------|
| `/api/accounts` | GET  | List accounts  | – | `[ { id, …, country } ]` |
| `/api/accounts` | POST | Create account | `{ "name":"Alice", "currency":"€", "country":"ES" }` | `{ "id":42, … }` |

Validation: `country` = 2-letter ISO, `currency` = 1-char symbol.  
Errors: **400** invalid payload · **409** duplicate `account_number`.

## 6. Front-end Views
* **HomeView.vue** – hero card + “Open Accounts” button  
* **AccountsView.vue** – grid plus **Country** column / filter  

## 7. Infrastructure & Environments

| Env | Trigger | App Service Plan | PostgreSQL | Purpose |
|-----|---------|-----------------|------------|---------|
| Dev | any branch except `main` | Free F1 | B0 (burstable) | Developer smoke tests |
| UAT | PR → `main` & `main` | **Basic B1** | **Burstable B1ms** | Acceptance testing |

Infra defined in `ie-bank-infra` Bicep; environment chosen via workflow inputs.

## 8. CI/CD & Branch Strategy

### GitHub Flow

```mermaid
graph LR
  A[feature/*] -->|PR| M(main)
  F[fix/*]      -->|PR| M
```
