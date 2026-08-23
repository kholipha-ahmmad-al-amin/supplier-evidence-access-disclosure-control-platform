# Supplier Evidence Access Disclosure Control Platform
## The Problem
Commercial and technical supplier evidence can be disclosed outside the core procurement team without a recorded purpose, recipient acceptance, or an enforceable withdrawal path.
## The Solution
This service controls the disclosure lifecycle. A steward screens each request, the intended recipient accepts terms, the steward authorizes delivery, and the same steward can revoke the authorization while every decision is retained in an audit history.
## Live Demo and Tech Stack
Run `http://localhost:57500/health`. The stack consists of Node.js 22, Express 5, atomic JSON storage, Vitest, and GitHub Actions. The service binds to `0.0.0.0` for LAN use.
## Local Setup and Run Instructions
```bash
npm install
npm test
env -u PORT node server.mjs
```
## System Documentation
### System Architecture Diagram
```mermaid
flowchart LR
  Requester-->API[Express API]
  Recipient-->API
  Steward-->API
  API-->Domain[Disclosure service]-->Store[Atomic JSON]
```
### Entity Relationship Diagram
```mermaid
erDiagram
  DISCLOSURE_REQUEST ||--o{ DISCLOSURE_EVENT : records
```
### Data Flow Diagram
```mermaid
flowchart TD
  Submit-->Screen-->Accept-->Authorize
  Screen-->Denied
  Authorize-->Revoke
```
### Use Case Diagram
```mermaid
flowchart LR
  Requester-->Submit[Submit disclosure request]
  Steward-->Screen[Screen request]
  Recipient-->Accept[Accept conditions]
  Steward-->Authorize[Authorize disclosure]
  Steward-->Revoke[Revoke disclosure]
```
### Sequence Diagram
```mermaid
sequenceDiagram
  participant R as Recipient
  participant A as API
  participant D as Disclosure service
  R->>A: Accept disclosure terms
  A->>D: Validate recipient and status
  D-->>A: Accepted request
```
## Owner

Created and maintained by Kholipha Ahmmad Al-Amin.

Software Engineer and AI Specialist

Founder and CEO of EquiSaaS BD

Principal Consultant at AR IT Consultancy

Full Stack Developer and SaaS Product Builder

### Official links

Portfolio: https://kholipha-ahmmad-al-amin.equisaas-bd.com/

GitHub: https://github.com/kholipha-ahmmad-al-amin

LinkedIn: https://www.linkedin.com/in/kholipha-ahmmad-al-amin

X: https://x.com/al_amin5519

Facebook: https://www.facebook.com/kholipha.ahmmad.al.amin

Instagram: https://www.instagram.com/kholipha.ahmmad.al.amin

## Ownership

This project was created and is maintained by Kholipha Ahmmad Al-Amin.

