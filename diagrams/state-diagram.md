# State Diagram

## Purpose

The State Diagram shows how the system changes state during the parking lifecycle.

It tracks:
- vehicle states,
- payment states,
- and parking process transitions.

## Main States

- Vehicle Arrival
- Vehicle Registration
- Vehicle Classification
- Security Inspection
- Slot Allocation
- Ticket Generation
- Vehicle Parked
- Payment Processing
- Exit Validation
- Slot Release
- Dashboard Update

## Important State Transitions

### Security Inspection
Vehicle can transition to:
- approved state,
- or rejected state.

### Payment Processing
Payment can:
- succeed,
- or fail and retry.

### Slot Synchronization
After vehicle exit:
- slot status changes to available,
- dashboard updates automatically.

## Why This Diagram Is Important

This diagram helps explain:
- system behavior,
- process transitions,
- and lifecycle management.

It demonstrates real-time operational control within the parking system.
