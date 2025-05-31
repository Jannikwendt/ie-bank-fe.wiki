# Requirements & Design Document

## 1. Vision & Scope
<!-- One-paragraph problem statement + high-level goals -->

## 2. Functional Requirements
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-1 | Home page at / opens *Accounts* view via button | Must |
| FR-2 | country field captured when creating a bank account | Must |

## 3. Non-Functional Requirements
*Performance, security, usability, …*

## 4. Data Model
*ER diagram; ccounts.country VARCHAR(2)*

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