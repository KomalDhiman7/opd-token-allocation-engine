# System Design & Allocation Logic

## Core Assumptions
- Each doctor has independent slots
- Capacity is defined per slot
- Emergency tokens can exceed soft capacity but never hard safety limits

---

## Data Models

### Slot
- slot_id
- doctor_id
- start_time
- end_time
- max_capacity
- hard_limit
- active_tokens

### Token
- token_id
- patient_id
- source
- priority_score
- status
- slot_id
- created_at

---

## Allocation Algorithm

### Case 1: Slot has available capacity
Assign token immediately.

### Case 2: Slot is full
- Compare incoming priority with lowest-priority active token
- If higher:
  - Defer lower-priority token
  - Insert incoming token
- Else:
  - Add incoming token to waitlist

---

## Emergency Handling
- Emergency tokens bypass soft capacity checks
- If hard limit reached:
  - Lowest-priority future token is deferred
  - Active consultations are never interrupted

---

## Dynamic Reallocation Triggers
- Cancellation
- No-show timeout
- Doctor delay
- Emergency insertion

Reallocation always prefers:
1. Same doctor
2. Same day
3. Highest-priority waitlisted token

---

## Tradeoffs
- Walk-ins absorb uncertainty
- Fairness is secondary to clinical urgency
- Predictability is prioritized over global optimization
