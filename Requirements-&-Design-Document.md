# Requirements & Design Document

## 1. Vision & Scope
IE Bank’s account-management portal should let business analysts demo account CRUD flows on an Azure-backed UAT stack that mirrors production.  
Release 1 adds a Home page (root URL) and captures the customer’s **country** to support regulatory reporting and marketing analytics.

## 2. Functional Requirements
| ID   | Requirement                                                            | Priority | Acceptance Criteria                                               |
|------|------------------------------------------------------------------------|----------|-------------------------------------------------------------------|
| FR-1 | Root URL (`/`) shows Home page with **“Open Accounts”** button         | Must     | Clicking button routes to `/accounts` client-side, no full reload |
| FR-2 | Account creation form includes **country** (ISO 2 code)                | Must     | POST `/api/accounts` persists `country`, GET lists it             |


## 3. Non-Functional Requirements


## 4. Data Model
## 4. Data Model

### Accounts table (after Release 1)

| Column         | Type        | Constraints / Default      | Purpose                         |
|----------------|-------------|----------------------------|---------------------------------|
| id             | INTEGER     | PK, auto-increment         | Internal surrogate key          |
| name           | VARCHAR(32) | NOT NULL                   | Account holder display name     |
| account_number | CHAR(20)    | NOT NULL, UNIQUE           | Random 20-digit value           |
| balance        | FLOAT       | NOT NULL, default 0        | Current balance                 |
| currency       | CHAR(1)     | NOT NULL, default `€`      | Currency symbol                 |
| **country**    | CHAR(2)     | NOT NULL                   | ISO-3166 code (`ES`, `DE`, …)   |
| status         | VARCHAR(10) | NOT NULL, default Active   | Lifecycle state                 |
| created_at     | DATETIME    | NOT NULL, default now      | Record creation timestamp       |

*The SQLAlchemy model adds `country = db.Column(db.String(2), nullable=False)`; Dev DB is recreated, UAT will be provisioned clean via Bicep.*


## 5. API Design
### Accounts endpoints (v1)

| Route | Verb | Purpose | Request JSON | Response → 200/201 JSON |
|-------|------|---------|--------------|-------------------------|
| `/api/accounts` | **GET** | List all accounts | – | `[ { id, name, account_number, balance, currency, country, status, created_at } ]` |
| `/api/accounts` | **POST** | Create account | `{ "name": "Alice", "currency": "€", "country": "ES" }` | `{ "id": 42, "account_number": "123…", "country": "ES", … }` |

*Validation rules*  
* `country` → two-letter ISO-3166, required.  
* `currency` → one-char symbol (`€`, `$`, `£`), required.  

Error codes  
* 400 Bad Request – missing/invalid `country` or `currency`  
* 409 Conflict – duplicate `account_number` (extremely rare)  


## 6. Front-end Views
*Wireframes for Home ? Accounts*

## 7. Infrastructure & Environments
*Dev (free) vs UAT (B1 / B1ms) table*


## 8. CI/CD & Branch Strategy

### GitHub Flow

```mermaid
graph LR
  A[feature/*] -->|PR| M(main)
  F[fix/*]      -->|PR| M

Developers branch off main (feature/* or fix/*).

Pushes to a topic branch trigger the Dev workflow.

A pull-request to main triggers the UAT workflow (build + deploy).

After review (≥ 1 approval) the PR is merged to main; the merge itself redeploys UAT.

main is the only long-lived branch; releases are cut from tags.

| Repo          | Rule                    | Proof                              |
| ------------- | ----------------------- | ---------------------------------- |
| ie-bank-fe    | Require PR before merge | ![fe-rule](assets/fe-bp.png)       |
| ie-bank-be    | Require PR + 1 approval | ![be-rule](assets/be-bp.png)       |
| ie-bank-infra | Require PR + 1 approval | ![infra-rule](assets/infra-bp.png) |


| Workflow file                 | Branch filter       | Environment | Manual trigger |
| ----------------------------- | ------------------- | ----------- | -------------- |
| `.github/workflows/fe.yml`    | `!main`             | Dev         | ✔              |
| `.github/workflows/fe.yml`    | `main`, PR → `main` | UAT         | ✔              |
| `.github/workflows/be.yml`    | same as above       | Dev / UAT   | ✔              |
| `.github/workflows/infra.yml` | same as above       | Dev / UAT   | ✔              |

`assets/fe-bp.png`, `assets/be-bp.png`, `assets/infra-bp.png`

## 9. Test Strategy
*Unit vs functional matrix; coverage targets*

## 10. Open Issues / Future Work
*Monitoring (App Insights) in Assignment 2*