# Clinic Appointment & Diagnostics Platform - ER Diagram

A clean, scalable **Entity Relationship Diagram (ERD)** for a modern digital clinic management system.  

This design supports the complete clinic workflow:
- Patient Appointment Booking
- Doctor Consultation / Visit
- Diagnostic Test Prescription
- Report Generation
- Payment Handling

---

## Project Overview

This ERD models a focused **clinic system** that handles:
- Multiple doctors with different specialties
- Patient registration and multiple visits
- Appointment scheduling with status tracking
- Actual consultations (separate from appointments to handle no-shows)
- Diagnostic tests prescribed during consultation
- Lab reports generated later
- Payments linked to appointments

Perfect for a real-world small-to-medium clinic digital transformation.

---

## ER Diagram

### View Interactive Diagram
**[Clinic-erd](/Clinic-Appointment-Diagnostics-Platform.png)**

### Diagram-as-Code

```eraser
Patient [icon: user, color: blue] {
    patientId int pk
    name string
    dateOfBirth date
    gender string
    phone string
    email string
    address string
}

Doctor [icon: user, color: green] {
    doctorId int pk
    name string
    specialty string
    phone string
    email string
}

Appointment [icon: calendar, color: orange] {
    appointmentId int pk
    patientId int
    doctorId int
    appointmentDate timestamp
    status string
    reason string
    createdAt timestamp
}

Consultation [icon: file-text, color: purple] {
    consultationId int pk
    appointmentId int
    patientId int
    doctorId int
    consultationDate timestamp
    notes string
    diagnosis string
}

DiagnosticTest [icon: activity, color: red] {
    testId int pk
    consultationId int
    testType string
    prescribedDate timestamp
    status string
}

Report [icon: file, color: teal] {
    reportId int pk
    testId int
    reportDate timestamp
    findings string
    details string
}

Payment [icon: credit-card, color: amber] {
    paymentId int pk
    appointmentId int
    patientId int
    amount decimal
    paymentDate timestamp
    status string
}

// Relationships

Appointment.patientId > Patient.patientId
Appointment.doctorId > Doctor.doctorId

Consultation.appointmentId - Appointment.appointmentId

DiagnosticTest.consultationId > Consultation.consultationId

Report.testId - DiagnosticTest.testId

Payment.appointmentId - Appointment.appointmentId