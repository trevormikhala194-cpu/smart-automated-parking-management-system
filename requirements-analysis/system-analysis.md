# System Analysis

# Project Title

Smart Automated Parking & Payment Management System

# Problem Statement

Many shopping mall parking systems rely heavily on manual processes during vehicle entry, security inspection, slot allocation, and payment processing. This causes long queues, congestion, inefficient parking space utilization, delayed exits, and poor parking management during peak hours.

The proposed system aims to automate and optimize parking operations to improve efficiency, reduce waiting time, enhance security verification, and streamline digital payment processing.

# Main Objective

To design a smart automated parking and payment management system that improves parking efficiency, reduces vehicle waiting time, enhances security verification, optimizes parking slot allocation, and automates multi-method payment processing in shopping mall parking environments.

# Specific Objectives

- Automate vehicle entry and exit processes
- Improve parking slot allocation
- Support intelligent vehicle classification
- Enhance security verification workflows
- Support multiple digital payment methods
- Improve real-time parking slot monitoring
- Reduce congestion and waiting time
- Improve parking analytics and reporting

# Functional Requirements

## Vehicle Registration
The system shall:
- register incoming vehicles,
- capture plate number,
- capture vehicle owner details.

## Vehicle Classification
The system shall classify vehicles into:
- Motorcycle
- Tuk Tuk
- Hatchback
- Saloon Car
- SUV
- Pickup Truck
- Van / Minivan
- Matatu / PSV
- Bus / Coach
- Lorry / Truck
- Emergency Vehicle
- VIP / Reserved Vehicle
- Electric Vehicle (EV)

## Security Inspection
The system shall:
- perform mandatory security inspection,
- approve or reject vehicle entry,
- log inspection details.

## Intelligent Slot Allocation
The system shall:
- detect available parking slots,
- match vehicle categories with suitable slot sizes,
- automatically assign parking slots.

## Ticket Generation
The system shall:
- generate QR parking tickets,
- record entry time.

## Payment Processing
The system shall support:
- M-Pesa STK Push
- M-Pesa Paybill / Till
- Tap-to-Pay (NFC)
- Debit / Credit Card
- QR Code Payment
- Cash Payment
- Subscription / Membership Payment

## Exit Validation
The system shall:
- validate parking tickets,
- validate payment,
- authorize vehicle exit.

## Real-Time Slot Synchronization
The system shall:
- release parking slot immediately after vehicle exit,
- update available slot count automatically,
- refresh parking dashboard in real time.

## Reporting
The system shall:
- generate parking reports,
- generate revenue reports,
- monitor parking occupancy,
- monitor parking activity.

# Non-Functional Requirements

## Performance
- fast slot allocation,
- fast payment processing,
- minimal delay during vehicle entry and exit.

## Security
- secure payment validation,
- controlled access management,
- inspection logging.

## Reliability
- accurate parking records,
- reliable transaction logging,
- real-time synchronization.

## Scalability
The system should support:
- multiple parking sections,
- increasing number of vehicles,
- future smart integrations.

# Actors

- Driver
- Security Officer
- Parking Attendant
- Admin
- Payment Gateway

# Core Modules

## Security Management Module
Handles:
- vehicle inspection,
- access approval,
- security incident logging.

## Parking Management Module
Handles:
- intelligent slot allocation,
- parking slot monitoring,
- vehicle tracking,
- real-time slot synchronization.

## Payment Management Module
Handles:
- payment processing,
- STK Push integration,
- tap-to-pay,
- payment validation,
- digital receipt generation.

## Reporting Module
Handles:
- occupancy reports,
- revenue analytics,
- parking statistics,
- activity logs.