# CureGuard_User_Documentation-
H F D D Fonseka

# CureGuard – User Documentation

**Live System:** [https://cureguard.dinethdilshan.live](https://cureguard.dinethdilshan.live)

CureGuard is a web-based Healthcare & Private Clinic Management System designed to streamline clinic operations and improve patient experience. This document serves as a **User Guide** explaining how to use the system from an end‑user perspective. It is intended for **patients, doctors, clinic staff, and administrators**.

> ⚠️ This documentation explains **how to use the system**, not how to run or deploy the project.

---

## 1. System Overview

CureGuard provides a centralized digital platform for:

* Patient registration and appointment booking
* Doctor scheduling and queue management
* Electronic Health Records (EHR)
* Billing, payments, and subscriptions
* Reports, analytics, and dashboards

The system is role-based, meaning features and access depend on the user type.

---

## 2. User Roles

CureGuard supports the following user roles:

* **Patient** – Book appointments, view medical history, manage subscriptions
* **Doctor** – Manage schedules, view patient records, update consultations
* **Clinic Staff / Receptionist** – Handle appointments, billing, and queue flow
* **Administrator** – System configuration, analytics, user management, reports

Each user logs in using secure authentication and sees a personalized dashboard.

---

## 3. Authentication & Account Management

### 3.1 User Registration

* New patients can register using the **Sign Up** option
* Required details:

  * Name
  * Email / Phone number
  * Password
* OTP verification may be used for account validation

### 3.2 Login

* Users log in using registered credentials
* Secure JWT-based authentication is used
* Session remains active until logout or token expiry

### 3.3 Profile Management

Users can:

* Update personal details
* Change password
* View role-specific information (doctor profile, patient profile, etc.)

---

## 4. Patient Features

### 4.1 Appointment Booking

* Patients select a doctor and available schedule date
* Time slots are not fixed; appointments are managed by **patient count per schedule**
* Appointment status:

  * Pending
  * Completed
  * Cancelled

### 4.2 Subscription & Healthcare Packages

* Patients can subscribe to:

  * Individual Packages
  * Couple Packages
  * Family Packages
* Subscription durations:

  * 6 months
  * 12 months
* Active subscriptions provide eligibility for special services and discounts

### 4.3 Medical Records

Patients can:

* View past consultations
* Access prescriptions
* Check lab test results (real-time updates)
* Track health progress via dashboard insights

### 4.4 Payments & Billing

* View invoices and payment history
* Secure online payments
* Automatic billing for appointments and subscriptions

---

## 5. Doctor Features

### 5.1 Doctor Schedule Management

* Doctors define schedules with:

  * Date
  * Start time & end time
  * Maximum patient count
* Doctors control patient flow within the schedule

### 5.2 Appointment Management

* View daily, weekly, and monthly appointments
* Update appointment status (completed / not completed)
* Access patient details during consultations

### 5.3 Patient Medical Records

Doctors can:

* View patient history
* Add diagnoses and notes
* Issue prescriptions
* Review lab results instantly

---

## 6. Queue & Waiting Room Management

* Real-time queue tracking for each doctor schedule
* Clinic staff manage patient progression
* Reduces overcrowding and waiting time
* Doctors are notified of the next patient

---

## 7. Clinic Staff / Receptionist Features

### 7.1 Appointment Handling

* Assist patients with bookings
* Manage walk-in patients
* Cancel or reschedule appointments

### 7.2 Billing & Payments

* Generate invoices
* Confirm payments
* Track outstanding balances

### 7.3 Patient Assistance

* View patient profiles
* Help with subscriptions and packages

---

## 8. Administrator Features

### 8.1 Dashboard & Analytics

* System-wide overview
* Appointment statistics
* Revenue and performance analysis
* Doctor-wise and date-wise insights

### 8.2 Reports Generation

Administrators can generate:

* Doctor-wise appointment reports
* Patient visit reports
* Payment and billing reports
* Date-range based summaries

Reports can be:

* Viewed online
* Printed or exported

### 8.3 User & System Management

* Manage doctors, staff, and clinic users
* Approve schedules
* Configure system settings

---

## 9. Notifications & Alerts

* Appointment confirmations
* Lab result availability alerts
* Subscription expiry notifications
* System updates

Notifications improve communication between patients, doctors, and clinics.

---

## 10. Security & Data Protection

* Secure authentication with JWT & refresh tokens
* Role-based access control (RBAC)
* Encrypted communication (HTTPS)
* Separation of authentication data and medical records

Patient privacy and data confidentiality are strictly maintained.

---

## 11. Supported Devices

CureGuard is a **web-based system** and works on:

* Desktop browsers
* Laptops
* Tablets

Mobile app integration is planned for future versions.

---

## 12. Getting Help

If you experience issues while using the system:

* Contact clinic administration
* Refer to on-screen validations and error messages

---

## 13. Conclusion

CureGuard simplifies clinic management by integrating appointments, medical records, billing, subscriptions, and analytics into a single secure platform. The system enhances efficiency for clinics while delivering a modern digital healthcare experience for patients.

---

© CureGuard Healthcare Management System
