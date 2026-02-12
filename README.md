# BloodBank-Management-ERD
Entity-Relationship Diagram (ERD) for a Hospital Blood Bank Management System focusing on data modeling, system design, and healthcare operations.

# HospitalBloodBank-SystemDesign

## Overview
This project presents a **complete Entity-Relationship Diagram (ERD)** for a **Hospital Blood Bank Management System**.
The system models real-world hospital operations involving **donors, recipients, blood stock, test reports, and administrative control**.

The goal of this project is to demonstrate **system modeling, data abstraction, and database design skills**

---

## Research & Design Objective
- Design a structured data model for hospital blood bank operations
- Identify key entities, attributes, and relationships
- Ensure data integrity between donors, recipients, and blood inventory
- Build a foundation for future **database implementation or healthcare system research**

---

## System Entities
The ERD includes the following core entities:

### Hospital
- Hospital_ID
- Hospital_Name
- Location
- Contact

### Donor
- Donor_ID
- Name
- Age
- Blood_Group
- Contact

### Recipient
- Recipient_ID
- Name
- Age
- Required_Blood_Group
- Contact
- Hospital_ID

### Blood_Stock
- Blood_ID
- Blood_Group
- Quantity
- Expiry_Date
- Storage_Location

### Donation_Record
- Donation_ID
- Donor_ID
- Blood_ID
- Donation_Date

### Request_Record
- Request_ID
- Recipient_ID
- Request_Date
- Status
- Fulfilled_By

### Test_Report
- Test_ID
- Donation_ID
- Result
- Remarks

### Admin
- Admin_ID
- Name
- Username
- Password
- Contact

---

## Key Relationships
- A **Hospital** manages multiple recipients and blood stock
- A **Donor** can make multiple donations
- Each **Donation_Record** produces a **Test_Report**
- **Blood_Stock** is updated after successful testing
- A **Recipient** can make multiple blood requests
- **Request_Record** may be fulfilled using available blood stock
- **Admin** manages registrations, records, and system integrity

---

## Design Highlights
- Clear separation of donor and recipient roles
- Blood testing ensures safety before stock availability
- Request fulfillment tracks blood usage
- Supports real hospital workflow scenarios
- Designed to reduce redundancy and maintain normalization

---

## Research Perspective
This ERD demonstrates:
- Real-world system abstraction
- Healthcare data modeling
- Readiness for database-backed implementation
- Strong foundation for **research in healthcare systems, databases, and information systems**

Such modeling is commonly used in **academic research, hospital information systems, and decision-support platforms**.

---

## Future Work
- Convert ERD into relational schema
- Implement the system using SQL or C++
- Add transaction handling and audit logs
- Analyze blood demand vs availability
- Extend system for multi-hospital integration

---

## Tools Used
- Draw.io (for ERD design)
- Conceptual database modeling principles

---

## Author
Fajar Ch  
BS Computer Science, 4th Semester  
Interested in Software Engineering, System Design, and Data Modeling
