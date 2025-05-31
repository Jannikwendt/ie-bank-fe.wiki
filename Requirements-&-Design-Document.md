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
*ER diagram; accounts.country VARCHAR(2)*

## 5. API Design
| Route | Verb | Purpose | Body/Params | Response |
|-------|------|---------|-------------|----------|
| /api/accounts | GET  | List accounts | – | 200 JSON[] |
| /api/accounts | POST | Create account | { name, balance, country } | 201 JSON |

## 6. Front-end Views
*Wireframes for Home ? Accounts*

## 7. Infrastructure & Environments
*Dev (free) vs UAT (B1 / B1ms) table*

## 8. CI/CD & Branch Strategy
*GitHub Flow diagram; branch-protection screenshot*

## 9. Test Strategy
*Unit vs functional matrix; coverage targets*

## 10. Open Issues / Future Work
*Monitoring (App Insights) in Assignment 2*