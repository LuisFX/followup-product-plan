# Follow Up — User Flows

## Flow 1: Member Onboarding (Post-Sale)

```mermaid
sequenceDiagram
    participant M as Member
    participant C as Closer
    participant V as VLO/Contracts
    participant S as System
    participant A as App

    Note over M,A: Sale is complete. Member has signed and paid.

    C->>S: Capture worksheet photo + tag add-ons
    V->>S: Validate against contract
    S->>S: Generate QR code
    V->>M: "Scan this to access your benefits"
    M->>A: Scan QR
    A->>S: Fetch member data
    S->>A: Return dossier + benefits
    A->>M: Show Dashboard with team photos + benefits
    M->>A: Accept / confirm
```

---

## Flow 2: Member Asks a Question (Green)

```mermaid
sequenceDiagram
    participant M as Member
    participant A as App
    participant T as Traffic Light
    participant L as LLM

    M->>A: "What time is check-in?"
    A->>T: Classify message
    T->>T: GREEN (operational)
    T->>L: Send to LLM
    L->>A: Response
    A->>M: "Check-in is at 3pm. We can't wait to welcome you!"
```

---

## Flow 3: Member Complains (Yellow — Balance of Value)

```mermaid
sequenceDiagram
    participant M as Member
    participant A as App
    participant T as Traffic Light
    participant B as Balance Calculator
    participant L as LLM
    participant D as Director

    M->>A: "I didn't know about this activation fee. I want to cancel."
    A->>T: Classify message
    T->>T: YELLOW (complaint + cancel intent)
    T->>B: Calculate Balance of Value
    B->>B: Sum gifts ($4,200) vs down payment ($2,500)
    B->>T: +$1,700 in member's favor
    T->>L: Inject balance + soft language prompt
    L->>A: Response with value card + offer to connect Director
    A->>M: Show response + "Would you like Ricardo to call you?"
    T->>D: Silent alert (optional for Yellow)
```

---

## Flow 4: Member Wants to Cancel (Red)

```mermaid
sequenceDiagram
    participant M as Member
    participant A as App
    participant T as Traffic Light
    participant D as Director

    M->>A: "This is fraud. I want to cancel and talk to my lawyer."
    A->>T: Classify message
    T->>T: RED (fraud, cancel, lawyer)
    T->>A: Pre-written empathetic response (no technical details)
    A->>M: "I understand this is serious. I've notified Director Ricardo for personal attention. He'll contact you shortly."
    T->>D: URGENT alert: Call member now
```

---

## Flow 5: Director Receives Alert

```mermaid
flowchart LR
    A[Red/Yellow Trigger] --> B[Alert System]
    B --> C[Push Notification]
    B --> D[WhatsApp / SMS]
    C --> E[Director's Phone]
    D --> E
    E --> F[Director taps: Call Member]
```
