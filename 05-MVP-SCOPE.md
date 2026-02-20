# Follow Up — MVP Scope

## MVP Definition

The **Minimum Viable Product** proves that the AI can handle post-sale support and reduce member stress without building a full platform. Focus: **retention and trust**.

---

## In Scope for MVP

### Member App (3 Tabs)

| Tab | Content |
|-----|---------|
| **Home** | Name, membership level, benefit counters, sales team photos + contacts |
| **Chat** | AI assistant with traffic light logic |
| **Vault** | Worksheet photo, contract, certificates |

### AI Brain

- Traffic Light Engine (Green / Yellow / Red)
- Balance of Value calculation
- Soft language / "Concierge" tone
- Escalation triggers for Red

### Backoffice

- Simple registration form: contract ID, add-ons, sales lineage
- QR code generation for member onboarding

### Data Model

- Member Dossier (contract, down payment, add-ons, lineage)
- Market Values table (reference prices for gifts)

---

## Out of Scope for MVP

| Feature | Reason |
|---------|--------|
| Booking / reservations | Explicitly not part of Follow Up |
| Payment gateway | Future phase |
| Referral program | Future phase |
| Proactive notifications | Future phase |
| Resort admin dashboard | Future phase |
| OCR auto-extraction from worksheet | Future phase; manual tags for MVP |
| CRM integration | Can be added later |

---

## MVP Success Criteria

1. **Member can** open app, see benefits, and ask questions in chat
2. **AI correctly** classifies Green / Yellow / Red and responds appropriately
3. **Balance of Value** displays when member complains about fees or restrictions
4. **Director receives** alert when Red is triggered
5. **Registration** takes under 2 minutes for VLO/Closer

---

## MVP Timeline (Indicative)

| Week | Focus |
|------|-------|
| 1 | AI tone of voice, response templates, trigger definitions |
| 2 | Data model setup; load first 10 test member profiles |
| 3 | Build UI: Dashboard + Chat |
| 4 | Beta testing with real members or internal staff |

---

## MVP Tech Stack (Suggested)

| Layer | Tool | Rationale |
|------|------|-----------|
| AI | Gemini API | Strong context window for contracts; cost-effective |
| Frontend | FlutterFlow or React Native | Cross-platform mobile |
| Backend / DB | Firebase or similar | Fast setup, auth, storage |
| Alerts | Make / Zapier or Twilio | Connect escalation to WhatsApp / push |

*Note: Stack is a suggestion; can be adapted to team skills.*
