# Project Vedik – Software Requirements Specification (SRS)

| **Version** | **Date** | **Status** | **Author** |
| :--- | :--- | :--- | :--- |
| 1.1 | 2026-07-02 | **Draft (Under Review)** | Swapnil Bawdane |

---

## 1. Introduction

### 1.1 Purpose
To define the functional, non-functional, and security requirements for **Project Vedik MVP**—a secure, AI-powered digital health locker tailored for Indian adults and family caregivers.

### 1.2 Scope
This document covers the **entire MVP lifecycle**: backend APIs, frontend dashboard, AI integration, and deployment architecture. It serves as the single source of truth for all engineering decisions until Version 1.0 launch.

---

## 2. Overall Description

### 2.1 User Personas
- **Primary (Raj, 45):** IT professional in Pune. Needs instant access to blood reports during doctor visits.
- **Secondary (Priya, 32):** Working mother caring for elderly parents. Needs to track multiple prescriptions daily.

### 2.2 Design Constraints
- Must comply with India's **Digital Personal Data Protection Act (DPDP)** 2023.
- Must display **medical disclaimers** on every AI output.
- **Accessibility:** Must meet WCAG 2.1 AA standards (keyboard navigation, screen reader support, large text mode).

---

## 3. Functional Requirements (FR)

### FR-01: User Authentication
| ID | Requirement |
| :--- | :--- |
| FR-01.1 | Register via Email and Password. |
| FR-01.2 | **JWT Authentication:** Access Token (15 min expiry), Refresh Token (7 days expiry). |
| FR-01.3 | Password reset via email OTP. |

### FR-02: Digital Health Locker
| ID | Requirement |
| :--- | :--- |
| FR-02.1 | Upload PDF, JPG, PNG (Default max: 25MB, configurable by admin). |
| FR-02.2 | Chronological list of all records. |
| FR-02.3 | Soft-delete records (30-day recovery window). |
| FR-02.4 | **Data Export:** Users can download all their data as a ZIP. |
| FR-02.5 | **Account Deletion:** Users can permanently delete their account and all associated data. |

### FR-03: AI Medical Report Explainer
| ID | Requirement |
| :--- | :--- |
| FR-03.1 | Extract text from uploaded images (OCR) and PDFs. |
| FR-03.2 | Send extracted text to **LLM Provider** for summarization. |
| FR-03.3 | **Vendor Agnostic:** Implementation must allow swapping OpenAI, Gemini, Claude, or local models via a configuration flag. |
| FR-03.4 | **AI Disclaimer:** Every AI output must contain a disclaimer. The text must be centrally configurable (via Admin Panel) for easy legal updates. |
| FR-03.5 | **User-Friendly Errors:** If OCR fails, show *"We couldn't read this document. Please upload a clearer scan."* (No 500 errors). |

### FR-04: Medicine Reminder
| ID | Requirement |
| :--- | :--- |
| FR-04.1 | Add medicines (Name, Dosage, Time of Day). |
| FR-04.2 | Toggle reminders On/Off. |
| FR-04.3 | Daily push notifications (Email / Browser Push). |
| FR-04.4 | Mark medicines as "Taken". |

### FR-05: Emergency QR Profile
| ID | Requirement |
| :--- | :--- |
| FR-05.1 | Generate unique QR code. |
| FR-05.2 | QR contains: Blood Group, Allergies, Medications, Emergency Contacts. |
| FR-05.3 | Download QR as high-res image. |
| FR-05.4 | **Zero-Auth Access:** QR display requires NO login (only the QR scan). |

---

## 4. Non-Functional Requirements (NFR)

| NFR-ID | Category | Requirement |
| :--- | :--- | :--- |
| NFR-01 | **Performance** | API response < 500ms for 90% of requests. |
| NFR-02 | **Availability** | 99.5% uptime. |
| NFR-03 | **Security** | TLS 1.3, Argon2 password hashing. |
| NFR-04 | **Audit Logs** | Every access to a HealthRecord must be logged (Who, What, When). |
| NFR-05 | **Accessibility** | WCAG 2.1 AA compliant. |
| NFR-06 | **Scalability** | Support 10,000 users without re-architecting. |

---

## 5. Security & Privacy Requirements

| ID | Requirement |
| :--- | :--- |
| SEC-01 | **Encryption at Rest:** AES-256 for stored records. |
| SEC-02 | **Rate Limiting:** 100 requests/minute per user to prevent abuse. |
| SEC-03 | **User Rights:** Users can Export all data, Delete account, Revoke permissions. |
| SEC-04 | **Audit Trail:** Immutable logs for all data access. |

---

## 6. AI Requirements (Specific)

| ID | Requirement |
| :--- | :--- |
| AI-01 | LLM Provider must be **configurable** (OpenAI initially). |
| AI-02 | RAG (Retrieval-Augmented Generation) to ground the model in medical context. |
| AI-03 | Prompt must include: *"Do not diagnose. Only explain the numbers and values."* |

---

## 7. Success Metrics (KPIs) – *Added per your feedback*

To consider MVP a success within 3 months of launch:

- **Users:** 500 registered users.
- **Engagement:** 1,000 uploaded reports.
- **AI Quality:** >80% user satisfaction on AI explanations (via feedback thumbs-up/down).
- **Speed:** Average upload-to-summary time < 10 seconds.

---

## 8. Out of Scope (MVP Only)

- ❌ Doctor/Hospital Dashboards.
- ❌ Telemedicine.
- ❌ Wearable Integration.
- ❌ Insurance Claims.
- ❌ Automated Disease Prediction.
- ❌ Native Mobile Apps.

---

## 9. Technical Stack (Signed Off)

| Layer | Technology |
| :--- | :--- |
| **Backend** | Django 5 + DRF |
| **Frontend** | Next.js 14 + Tailwind CSS |
| **Database** | PostgreSQL 16 |
| **Cache** | Redis |
| **Storage** | S3-Compatible (AWS S3 / R2 / DO Spaces) |
| **AI** | Provider-Agnostic (OpenAI initially) |
| **Infra** | Docker, Nginx, GitHub Actions |

---

## 10. Sign-off

| Role | Name | Date |
| :--- | :--- | :--- |
| **Founder** | Swapnil Bawdane | 2026-07-02 |
| **Technical Advisor** | AI (ChatGPT) | 2026-07-02 |