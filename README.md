# SWYNEX: Support Intents & Test Cases

A structured repository for defining customer support intents, training utterances, and evaluation test cases for the SWYNEX support assistant.

## Repository Structure

- **`intents/`** — Core intent definitions, descriptions, slot/entity requirements, and baseline utterance examples.
- **`test_cases/`** — Evaluation datasets categorized by standard queries (`positive_cases.json`), boundary/ambiguous inputs (`edge_cases.json`), and fallback scenarios (`out_of_scope.json`).
- **`scripts/`** — Python validation utilities to verify JSON schema consistency and prevent duplicate utterances across intents.

## Intent Naming Convention

Use `domain.action` in `snake_case` for consistency:
- `billing.check_invoice`
- `account.reset_password`
- `order.track_shipment`
- `support.escalate_agent`

## Test Case Format

Each test case entry should follow a consistent schema:

```json
{
  "id": "TC-001",
  "utterance": "Where is my order #12345?",
  "expected_intent": "order.track_shipment",
  "expected_entities": {
    "order_id": "12345"
  },
  "category": "positive"
}
