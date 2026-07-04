# Hospital Appointment Booking System

## Project Title
Hospital Appointment Booking System

## Project Description
Hospital Appointment Booking System is a web-based application that allows patients to book appointments with doctors online. The system helps hospitals manage doctors, patients, and appointments efficiently, reducing manual paperwork and improving patient experience.

---

# Objectives

- Develop a secure web-based hospital appointment system.
- Reduce manual appointment booking.
- Allow patients to book appointments online.
- Help doctors manage appointments efficiently.
- Provide an admin panel to manage the complete hospital system.
- Store all information securely in MySQL database.

---

# Technologies Used

## Frontend
- HTML5
- CSS3
- Bootstrap 5
- JavaScript

## Backend
- Java
- Spring Boot
- REST API

## Database
- MySQL (XAMPP)

## Version Control
- Git
- GitHub

## Additional Technologies
- Email Notification
- JWT Authentication
- Form Validation

---

# User Roles

## Admin

- Login
- Dashboard
- Manage Doctors
- Manage Patients
- View All Appointments
- Approve Appointments
- Reject Appointments
- Manage Departments
- Reports

---

## Doctor

- Login
- Dashboard
- View Today's Appointments
- View Patient Details
- Update Appointment Status
- View Appointment History

---

## Patient

- Register
- Login
- Update Profile
- Search Doctors
- View Doctor Details
- Book Appointment
- Cancel Appointment
- View Appointment History

---

# Main Modules

1. Authentication Module
2. Patient Management
3. Doctor Management
4. Appointment Management
5. Admin Dashboard
6. Email Notification
7. Reports

---

# Database Tables

## Admin

- admin_id
- name
- email
- password

## Doctors

- doctor_id
- name
- specialization
- experience
- phone
- email
- available_days
- available_time

## Patients

- patient_id
- name
- gender
- age
- phone
- email
- password
- address

## Appointments

- appointment_id
- patient_id
- doctor_id
- appointment_date
- appointment_time
- status
- created_at

## Departments

- department_id
- department_name

---

# Features

- Secure Login
- Registration
- Doctor Search
- Book Appointment
- Appointment Approval
- Appointment Cancellation
- Appointment History
- Dashboard Analytics
- Responsive Design
- Email Notification
- Input Validation

---

# Frontend Pages

- Home
- About
- Contact
- Login
- Register
- Patient Dashboard
- Doctor Dashboard
- Admin Dashboard
- Book Appointment
- Appointment History
- Manage Doctors
- Manage Patients

---

# Backend APIs

- Authentication API
- Patient API
- Doctor API
- Appointment API
- Admin API

---

# Validation

- Required Fields
- Email Validation
- Mobile Number Validation
- Password Validation
- Date Validation
- Time Slot Validation

---

# Project Workflow

Patient Registration

↓

Login

↓

Search Doctor

↓

Select Date & Time

↓

Book Appointment

↓

Appointment Stored in MySQL

↓

Doctor/Admin Reviews Appointment

↓

Appointment Approved / Rejected

↓

Patient Receives Email Notification

---

# Folder Structure

hospital-appointment-frontend

hospital-appointment-backend

---

# Future Enhancements

- Online Payment
- Video Consultation
- SMS Notification
- AI Chatbot
- Medical Record Management
- Prescription Upload
- QR Code Appointment Verification

---

# Project Outcome

The Hospital Appointment Booking System provides an efficient and secure platform for hospitals to manage appointments digitally. It improves hospital workflow, saves time, reduces paperwork, and enhances patient satisfaction.
