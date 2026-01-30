# API Design

## Create Token
POST /tokens

Request:
{
  patient_id,
  doctor_id,
  slot_id,
  source
}

Response:
{
  token_id,
  status,
  assigned_slot,
  queue_position
}

---

## Cancel Token
POST /tokens/{id}/cancel

---

## Slot Status
GET /slots/{slot_id}/status

Returns:
- Active tokens
- Waitlist
- Remaining capacity

---

## Emergency Token
POST /tokens/emergency

Overrides normal allocation rules.
