# Functional Requirements Specification
## Vehicle Rental Management System (VRMS)

| Document Metadata | Details |
|---|---|
| Document ID | DOC-01-FR |
| Version | V-1.1 |
| Project | Vehicle Rental Management System (VRMS) |
| Author | Pratyush Bidari |
| Stakeholder / Owner | Project Team |
| Reviewed By | Pending team review |
| Approved By | Pending instructor approval |
| Created On | December 13, 2026 |
| Last Updated | December 13, 2026 |
| Status | Draft – Updated version |
| Change Description | Clarified existing requirements and added validation details based on the project scope and testing observations. |

## 1. Introduction

This document describes the functional requirements of the Vehicle Rental Management System (VRMS). It defines the main functions the system is expected to provide to customers, rental staff, and administrators.

## 2. Functional Requirements

| ID | Functional Requirement | Priority | Sprint |
|---|---|---|---|
| FR-01 | The system shall allow new customers to register an account using the required personal and contact information. It shall prevent registration with an email address that is already associated with an existing account. | High | Sprint 1 |
| FR-02 | The system shall allow registered customers to log in using their account credentials. | High | Sprint 1 |
| FR-03 | The system shall display vehicles that are currently available for rental. | High | Sprint 1 |
| FR-04 | The system shall display vehicle details and rental prices so customers can compare available options. | High | Sprint 1 |
| FR-05 | The system shall allow customers to search for vehicles by vehicle type. | Medium | Sprint 1 |
| FR-06 | The system shall allow customers to book an available vehicle for selected rental dates. | High | Sprint 2 |
| FR-07 | The system shall allow customers to view their booking details, including the selected vehicle, rental dates, and booking status. | High | Sprint 2 |
| FR-08 | The system shall allow customers to cancel an eligible booking. | Medium | Sprint 2 |
| FR-09 | The system shall provide a confirmation when a vehicle booking is successfully created. | Medium | Sprint 2 |
| FR-10 | The system shall allow customers to make payments for their rental bookings and shall not accept a payment amount greater than the outstanding balance. | High | Sprint 2 |
| FR-11 | The system shall generate a payment receipt after a rental payment is successfully completed. | Medium | Sprint 2 |
| FR-12 | The system shall allow administrators to add new vehicles to the rental catalog. | High | Sprint 1 |
| FR-13 | The system shall allow administrators to update vehicle details, specifications, and rental prices. | Medium | Sprint 1 |
| FR-14 | The system shall allow administrators to manage vehicle availability and prevent a vehicle from being booked for overlapping rental periods. | Medium | Sprint 1 |
| FR-15 | The system shall allow staff or administrators to review, approve, and update customer bookings. | High | Sprint 3 |
| FR-16 | The system shall allow staff to record vehicle pickup information and the date the rental begins. | Medium | Sprint 3 |
| FR-17 | The system shall allow staff to record vehicle return information and update the vehicle's availability after return. | Medium | Sprint 3 |
| FR-18 | The system shall allow administrators to generate summary reports about bookings, payments, and rentals. | Medium | Sprint 3 |

## 3. Version History

| Version | Date | Description of Changes |
|---|---|---|
| V-1.0 | December 12, 2026 | Initial functional requirements covering customer accounts, vehicles, bookings, payments, rental operations, and reports. |
| V-1.1 | December 13, 2026 | Clarified requirement wording and added explicit duplicate-email and overpayment validation. Clarified prevention of overlapping vehicle bookings. |

## 4. Review Note

V-1.1 records clarified and additional functional requirements identified from the project scope and testing observations. Their implementation should be verified during development and testing. This version is a draft pending team review and instructor approval.
