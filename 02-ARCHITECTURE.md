# Follow Up — Architecture

## System Overview

Follow Up is a **post-sale service platform** with three main layers: Member App, AI Brain, and Backoffice. Data flows from the resort's contract process into the member's app and AI context.

---

## High-Level Architecture Diagram

```mermaid
flowchart TB
    subgraph Resort["Resort / Sales Operations"]
        VLO[VLO / Contracts Dept]
        Closer[Closer / Sales Rep]
        Director[Director / Manager]
    end

    subgraph Registration["Member Registration Flow"]
        VLO --> |Validate & Approve| RegForm[Registration Form]
        Closer --> |Photo + Tags| RegForm
        RegForm --> |QR Code| MemberApp
    end

    subgraph DataLayer["Data Layer"]
        DB[(Member Dossier DB)]
        MarketValues[(Market Values Table)]
        DB --> MarketValues
    end

    subgraph MemberApp["Member App (Mobile)"]
        Dashboard[Dashboard - My Benefits]
        Chat[AI Chat Interface]
        Vault[Vault - Documents]
    end

    subgraph AIBrain["AI Brain"]
        TrafficLight{Traffic Light Engine}
        LLM[LLM - Gemini/GPT]
        TrafficLight --> |Green| LLM
        TrafficLight --> |Yellow| BalanceCalc[Balance of Value Calculator]
        BalanceCalc --> LLM
        TrafficLight --> |Red| Escalation[Escalation Handler]
    end

    subgraph Alerts["Alert System"]
        Escalation --> |Push/WhatsApp| Director
    end

    MemberApp --> TrafficLight
    TrafficLight --> DB
    TrafficLight --> MarketValues
    RegForm --> DB
```

---

## Component Breakdown

### 1. Member App (Mobile-First)

| Component | Purpose |
|-----------|---------|
| **Dashboard** | Shows member's benefits, sales team photos, benefit counters (weeks, certificates, credits) |
| **AI Chat** | Primary interface for questions; sends messages to Traffic Light Engine |
| **Vault** | Stores worksheet photo, contract, digital certificates |

### 2. AI Brain

| Component | Purpose |
|-----------|---------|
| **Traffic Light Engine** | Classifies each message as Green, Yellow, or Red before any response |
| **Balance of Value Calculator** | Sums gift values vs. down payment; used in Yellow scenarios |
| **LLM** | Generates responses with concierge tone; uses "soft language" dictionary |
| **Escalation Handler** | Triggers alerts to Director when Red is detected |

### 3. Data Layer

| Entity | Description |
|--------|-------------|
| **Member Dossier** | Contract ID, member name, down payment, add-ons, sales lineage (Liner, Closer, VLO, Director) |
| **Market Values Table** | Reference prices for gifts (cruise cert, week, dinner, leisure cash) |

### 4. Registration Flow

| Step | Actor | Action |
|------|-------|--------|
| 1 | Closer | Captures worksheet photo, tags add-ons (quick icons) |
| 2 | VLO / Contracts | Validates against legal contract; approves |
| 3 | System | Generates QR code for member |
| 4 | Member | Scans QR, downloads app, sees pre-loaded benefits |

---

## Traffic Light Logic Flow

```mermaid
flowchart TD
    A[Member sends message] --> B{Traffic Light Engine}
    B --> |Contains: cancel, fraud, lawyer, etc.| C[RED]
    B --> |Contains: fee, restriction, cost, etc.| D[YELLOW]
    B --> |Operational question| E[GREEN]

    C --> F[Block technical response]
    F --> G[Notify Director immediately]
    G --> H[Pre-written empathetic message]

    D --> I[Calculate Balance of Value]
    I --> J[Inject value summary into context]
    J --> K[LLM generates response with soft language]
    K --> L[Offer to connect with Director]

    E --> M[LLM responds directly with enthusiasm]
```

---

## Data Flow: Balance of Value

```mermaid
flowchart LR
    A[Member Dossier] --> B[Add-ons list]
    C[Market Values Table] --> B
    B --> D[Sum gift values]
    D --> E[Compare to down payment]
    E --> F{Balance positive?}
    F --> |Yes| G[Show: You already gained $X]
    F --> |No| H[Show benefits list only]
```

---

## Integration Points

| System | Purpose |
|--------|---------|
| **Resort CRM** | Optional; can feed contract data instead of manual registration |
| **WhatsApp / Push** | Send escalation alerts to Director |
| **LLM API** | Gemini, GPT, or Claude for chat responses |

---

## Security & Safeguards

- **Red topics** never receive technical or legal explanations from the AI
- **Director contact** is always offered in Yellow; mandatory handoff in Red
- **Data edits** supported: benefits can be marked as redeemed; sales lineage can be updated when staff changes
