# Follow Up — Data Model

## Overview

Two main data structures feed the AI and the member app: **Market Values** (reference) and **Member Dossier** (per member).

---

## 1. Market Values Table (Reference)

Used by the AI to calculate "Balance of Value" when a member complains.

| Code | Concept | Est. Retail Value | Notes |
|------|---------|------------------|-------|
| CERT_CRU | Cruise Certificate (7 nights) | $1,200 USD | Based on double cabin, external |
| WK_PLAT | Free Week (Platinum) | $1,500 USD | Avg rack rate, Jr. suite |
| LASH_100 | Leisure Cash / Credits | $100 USD | 1:1 value |
| DIN_Bien | Welcome Dinner | $150 USD | Premium dinner for 2 + wine |
| CERT_FLY | Flight Certificate | $400 USD | Avg round-trip |

*Values are configurable per resort.*

---

## 2. Member Dossier (Per Member)

| Field | Example | Purpose |
|-------|---------|---------|
| Contract ID | 123-45678-9 | Unique identifier (formatted) |
| Member Name | Juan Pérez | Personalization |
| Membership Level | Platinum | Display, logic |
| Join Date | 2026-02-19 | Anniversaries, logic |
| Down Payment | $2,500 USD | Balance of Value calculation |
| Activation Fee | $450 USD | Often a pain point |
| Add-ons | [CERT_CRU, WK_PLAT, WK_PLAT] | List of gift codes + quantities |
| Liner | Carlos Gómez | Sales lineage |
| Closer | Roberto Martínez | Sales lineage |
| VLO | Ana Solís | Sales lineage |
| Director | Ricardo S. | Escalation contact |
| Worksheet Photo | URL | Stored in vault |
| Contract Document | URL | Stored in vault |

---

## 3. Add-ons Wallet (Nested)

| Field | Example | Purpose |
|-------|---------|---------|
| Code | CERT_CRU | Links to Market Values |
| Quantity | 1 | How many |
| Status | active / redeemed | For Balance of Value (only count active) |

---

## 4. Editable Fields

All data can be updated after registration:

- **Benefits consumed** — Mark dinner as "redeemed"; exclude from future Balance of Value
- **Sales lineage** — If Closer leaves, redirect to current Post-Sale Director
- **Down payment / investment** — If member upgrades or pays more
- **Market values** — Adjust retail estimates per resort

---

## 5. Entity Relationship (Conceptual)

```mermaid
erDiagram
    MEMBER_DOSSIER ||--o{ ADD_ON : has
    MEMBER_DOSSIER }o--|| SALES_LINEAGE : references
    MARKET_VALUES ||--o{ ADD_ON : prices
    
    MEMBER_DOSSIER {
        string contract_id PK
        string member_name
        float down_payment
        string director
    }
    
    ADD_ON {
        string code FK
        int quantity
        string status
    }
    
    MARKET_VALUES {
        string code PK
        float value
        string concept
    }
```
