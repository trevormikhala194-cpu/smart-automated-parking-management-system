# Use Case Diagram

## Purpose

The Use Case Diagram illustrates how different users interact with the Smart Automated Parking & Payment Management System.

It defines:
- the system scope,
- system functionalities,
- user responsibilities,
- and interactions between external actors and the system.

This diagram acts as the foundation for the overall system design because it identifies the major services provided by the system.

# Main Actors

## 1. Driver

The Driver is the main user of the parking system.

### Responsibilities
- Register vehicle details
- Select preferred payment method
- Initiate parking payment
- Request vehicle exit

### Why This Actor Is Important
Drivers interact directly with the parking workflow from entry to exit. Their interaction determines how efficiently the system operates during peak hours.

## 2. Security Officer

The Security Officer is responsible for enforcing safety and access control before vehicle entry.

### Responsibilities
- Perform vehicle inspection
- Approve vehicle entry
- Reject suspicious or unauthorized vehicles
- Record inspection remarks

### Why This Actor Is Important
This role enhances:
- parking security,
- access control,
- and safety management.

It ensures that all vehicles entering the parking area are verified.

## 3. Parking Attendant

The Parking Attendant manages parking operations inside the facility.

### Responsibilities
- Classify vehicle type
- Check parking slot availability
- Assign suitable parking slot
- Generate QR parking ticket
- Calculate parking fee
- Assist with exit processing

### Why This Actor Is Important
This role improves:
- parking coordination,
- vehicle organization,
- and operational efficiency.

The attendant also supports intelligent slot allocation based on vehicle size and category.

## 4. System Admin

The Admin oversees the entire parking management system.

### Responsibilities
- Monitor parking activity
- Generate occupancy reports
- Generate revenue reports
- Monitor system performance

### Why This Actor Is Important
The Admin role supports:
- decision making,
- operational monitoring,
- and performance analysis.

## 5. Payment Gateway

The Payment Gateway represents external payment services integrated into the system.

Examples include:
- M-Pesa STK Push,
- Tap-to-Pay,
- card processing systems.

### Responsibilities
- Process digital payments
- Validate transactions
- Confirm payment status

### Why This Actor Is Important
This integration improves:
- payment speed,
- transaction reliability,
- and reduces manual cash handling.

# Main Use Cases

## Register Vehicle
Captures:
- vehicle number plate,
- owner details,
- and vehicle information.

## Classify Vehicle Type
The system categorizes vehicles into:
- Saloon,
- SUV,
- Truck,
- Motorcycle,
- PSV,
- and other supported categories.

This supports intelligent parking slot allocation.

## Perform Security Inspection
Ensures:
- vehicle safety verification,
- access approval,
- and security logging.

## Check Slot Availability
The system checks:
- available parking spaces,
- suitable slot sizes,
- and parking section status.

## Automatically Assign Parking Slot
The system intelligently allocates:
- suitable parking slot,
- based on vehicle category and size.

This improves:
- parking efficiency,
- and space optimization.

## Generate QR Parking Ticket
The system generates:
- digital parking ticket,
- QR code,
- entry timestamp.

This improves:
- tracking,
- faster validation,
- and digital parking operations.

## Calculate Parking Fee
The system calculates parking charges based on:
- parking duration,
- vehicle category,
- and payment rules.

## Select Payment Method
The driver can choose:
- M-Pesa STK Push,
- cash payment,
- card payment,
- NFC tap-to-pay,
- QR payment,
- or subscription payment.

## Process Payment
The system:
- initiates payment,
- validates transaction,
- confirms payment success.

## Validate Payment
Ensures:
- payment completion,
- before exit authorization is granted.

## Open Exit Gate
The system grants exit access after:
- payment validation,
- and ticket verification.

## Release Parking Slot
Once vehicle exits:
- the assigned slot becomes available again.

## Update Available Slot Count
The system updates:
- available parking spaces,
- occupied slots,
- and parking statistics in real time.

## Refresh Parking Dashboard
The dashboard automatically updates:
- parking occupancy,
- slot availability,
- and operational statistics.

## Generate Reports
The system generates:
- revenue reports,
- occupancy reports,
- activity logs,
- and parking analytics.

## Monitor Parking Activity
The Admin monitors:
- parking operations,
- traffic flow,
- and system performance.

# Why This Diagram Is Important

The Use Case Diagram is important because it:

- identifies all major system users,
- defines core system functionalities,
- establishes system boundaries,
- supports system analysis,
- and acts as a blueprint for other UML diagrams.

It provides a high-level understanding of how the Smart Automated Parking & Payment Management System operates.

   