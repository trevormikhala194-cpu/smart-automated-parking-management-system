# Class Diagram

## Purpose

The Class Diagram represents the static structure of the system.

It models:
- system entities,
- attributes,
- and relationships between objects.

## Main Classes

### Vehicle
Stores:
- vehicle details,
- vehicle category,
- owner information.

### ParkingSlot
Stores:
- slot category,
- slot size,
- slot availability status.

### ParkingRecord
Stores:
- entry time,
- exit time,
- parking fee,
- payment status.

### Payment
Handles:
- payment method,
- transaction records,
- payment validation.

### SecurityInspection
Stores:
- inspection status,
- inspection remarks,
- inspection timestamps.

### Ticket
Handles:
- QR ticket generation,
- ticket issue details.

### ParkingStatistics
Tracks:
- total slots,
- occupied slots,
- available slots.

## Relationships

- Vehicles are assigned parking records
- Parking slots are allocated to vehicles
- Payments are linked to parking records
- Vehicles undergo security inspection

## Why This Diagram Is Important

This diagram helps define:
- database structure,
- backend object relationships,
- and system architecture.

It also acts as a foundation for future backend implementation using Django and MySQL/Postgre.
