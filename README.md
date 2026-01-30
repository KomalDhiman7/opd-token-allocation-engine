# OPD Token Allocation Engine

## Overview
This project designs a backend token allocation system for hospital OPD workflows.
The goal is to handle real-world variability while respecting capacity limits and
clinical priority.

This is a design-first backend assignment focusing on correctness, fairness,
and operational realism rather than UI.

---

## Problem Summary
- Doctors operate in fixed time slots
- Each slot has a hard capacity limit
- Tokens arrive from multiple sources with different priorities
- System must adapt to cancellations, no-shows, delays, and emergencies

---

## Key Design Principles
- Hard safety limits are never violated
- Emergency care always wins
- Allocation decisions are explainable
- System remains predictable under stress

---

## Priority Model
Emergency > Paid Priority > Follow-up > Online Booking > Walk-in

Priority is configurable and not hardcoded.

---

## High-Level Flow
1. Token request arrives
2. Slot capacity evaluated
3. Priority-based allocation applied
4. Waitlist or reallocation triggered if needed
5. State updated atomically

---

## Failure Handling
- Atomic slot locking during reallocation
- Idempotent cancellation APIs
- Graceful handling of notification failures

---

## Simulation Summary
A one-day OPD simulation with 3 doctors demonstrates:
- Emergency handling without system breakdown
- Fair redistribution on cancellations
- No hard-limit violations
