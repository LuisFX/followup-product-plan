# Follow Up — Features

## MVP Feature Set

### 1. Member Dashboard ("My Investment")

| Feature | Description |
|---------|-------------|
| **Welcome header** | Member name, membership level, photo with sales team |
| **Benefit bubbles** | Visual counters: "2 Free Weeks", "1 Cruise Certificate", "Welcome Dinner" |
| **Sales team cards** | Photos and names of Liner, Closer, VLO; direct contact buttons |
| **Contract summary** | Contract ID (formatted with hyphens), key dates |

### 2. AI Chat ("Follow Up AI")

| Feature | Description |
|---------|-------------|
| **Conversational interface** | Clean chat where member types questions |
| **Traffic Light responses** | Green = direct answer; Yellow = value balance + soft language; Red = handoff to Director |
| **Balance of Value cards** | In-chat visual showing gift values vs. down payment when relevant |
| **Director connection** | "Would you like [Director Name] to call you?" with one-tap confirmation |

### 3. Vault ("Bóveda")

| Feature | Description |
|---------|-------------|
| **Worksheet photo** | Digital copy of the numbers sheet from the sale |
| **Contract document** | Digital contract for reference |
| **Digital certificates** | Cruise, flight, or other gift certificates stored in-app |

### 4. Registration / Backoffice

| Feature | Description |
|---------|-------------|
| **Quick registration** | Closer captures worksheet photo + tags add-ons; VLO validates |
| **Add-on checklist** | Weeks, certificates, leisure cash, dinners, amenities |
| **Sales lineage assignment** | Link Liner, Closer, VLO, Director to each member |
| **QR generation** | One-time code for member to download app with pre-loaded data |

---

## AI Traffic Light System (Detail)

### 🟢 Green — Operational Questions

**Examples:** "What time is check-in?", "Do I have airport transport?", "What's the RCI phone number?"

**AI behavior:** Respond immediately with enthusiasm. No escalation.

---

### 🟡 Yellow — Strategic / Complaints

**Examples:** "Why can't I book Christmas?", "I didn't know about this fee", "Why does exchange cost extra?"

**AI behavior:**
1. Validate the member's concern
2. Run **Balance of Value** (sum gifts vs. down payment)
3. Use "soft language" (e.g., "membership" not "contract", "investment" not "cost")
4. Offer to connect with Director for a "possible exception"

---

### 🔴 Red — Crisis / Sensitive

**Trigger words:** Cancel, fraud, lawyer, PROFECO, lawsuit, etc.

**AI behavior:**
1. Stop all technical or legal explanations
2. Send empathetic message: "I've notified your Director Senior [Name] for personal attention."
3. Trigger immediate alert to Director (push / WhatsApp)
4. Do not discuss penalties, fees, or legal terms

---

## "Soft Language" Dictionary

| Avoid | Use Instead |
|-------|-------------|
| Contract | Membership / Investment |
| Clause | Condition for your protection |
| Cost / Payment | Investment in your vacations |
| Restriction | Exclusivity parameters |
| No se puede | Let me see what exception we can find |

---

## Post-MVP Features (Future)

| Feature | Description |
|---------|-------------|
| **Proactive notifications** | "Your anniversary is in 30 days — here's a gift" |
| **Referral program** | One-click invite; track rewards |
| **Payment transparency** | Account status, payment history, invoices |
| **Resort admin dashboard** | Member health indicators, NPS, escalation metrics |
| **OCR for worksheet** | Auto-extract data from worksheet photo instead of manual tags |
