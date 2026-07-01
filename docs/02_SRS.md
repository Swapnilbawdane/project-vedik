# Project Vedik – Software Requirements Specification (SRS)

| **Version** | **Date** | **Status** | **Author** |
| :--- | :--- | :--- | :--- |
| 1.0 | 2026-07-02 | Approved for Sprint 0 | Swapnil Bawdane |

---

## 1. Introduction

### 1.1 Purpose
To define the functional, non-functional, and security requirements for **Project Vedik MVP**—a secure, AI-powered digital health locker tailored for Indian adults and family caregivers.

### 1.2 Scope
This document covers the **entire MVP lifecycle**: backend APIs, frontend dashboard, AI integration, and deployment architecture. It serves as the single source of truth for all engineering decisions until Version 1.0 launch.

### 1.3 Definitions & Acronyms
- **MVP**: Minimum Viable Product.
- **SRS**: Software Requirements Specification.
- **JWT**: JSON Web Token (Authentication).
- **OCR**: Optical Character Recognition (Extracting text from images).

---

## 2. Overall Description

### 2.1 User Personas (Reference)
- **Primary (Raj, 45):** IT professional in Pune. Lost paper reports twice this year. Needs to access blood reports instantly during doctor visits.
- **Secondary (Priya, 32):** Working mother caring for elderly parents. Needs to track 4 different prescriptions daily.

### 2.2 Operating Environment
- **Web:** Chrome, Firefox, Safari (Latest 2 versions).
- **Mobile:** Responsive design (future native apps planned).
- **Internet:** Works on low-bandwidth (2G/3G) for basic text access.

### 2.3 Design Constraints
- Must comply with India's **Digital Personal Data Protection Act (DPDP)** 2023.
- Must display **medical disclaimers** on every AI-generated output.
- Must be deployable on standard cloud VMs (no proprietary hardware).

---

## 3. Functional Requirements (FR)

### FR-01: User Authentication
| ID | Requirement |
| :--- | :--- |
| FR-01.1 | Users shall register using Email and Password. |
| FR-01.2 | Authentication shall use JWT tokens with a 24-hour expiry. |
| FR-01.3 | Users shall reset passwords via email OTP. |

### FR-02: Digital Health Locker
| ID | Requirement |
| :--- | :--- |
| FR-02.1 | Users shall upload PDF, JPG, and PNG files (max 10MB each). |
| FR-02.2 | Users shall view a chronological list of all uploaded records. |
| FR-02.3 | Users shall delete records (soft-delete with 30-day recovery window). |
| FR-02.4 | Users shall download their own files. |

### FR-03: AI Medical Report Explainer
| ID | Requirement |
| :--- | :--- |
| FR-03.1 | System shall extract text from uploaded images (OCR) and PDFs. |
| FR-03.2 | System shall send extracted text to LLM for summarization. |
| FR-03.3 | Output shall be in **plain, simple language** (Hindi/English mix initially). |
| FR-03.4 | Every AI output **must** display the disclaimer: *"This is an AI-generated summary. Please consult a doctor for clinical decisions."* |

### FR-04: Medicine Reminder
| ID | Requirement |
| :--- | :--- |
| FR-04.1 | Users shall add medicines (Name, Dosage, Time of Day). |
| FR-04.2 | Users shall toggle reminders **On/Off**. |
| FR-04.3 | System shall send daily push notifications (via email / browser push). |
| FR-04.4 | Users shall mark medicines as "Taken" for today. |

### FR-05: Emergency QR Profile
| ID | Requirement |
| :--- | :--- |
| FR-05.1 | System shall generate a unique QR code for each user. |
| FR-05.2 | QR code shall encode: Blood Group, Allergies, Current Medications, Emergency Contacts. |
| FR-05.3 | Users shall download the QR as a high-resolution image. |
| FR-05.4 | Emergency access shall NOT require login (only QR scan). |

---

## 4. Non-Functional Requirements (NFR)

| NFR-ID | Category | Requirement |
| :--- | :--- | :--- |
| NFR-01 | **Performance** | API response time < 500ms for 90% of requests. |
| NFR-02 | **Availability** | 99.5% uptime during MVP phase. |
| NFR-03 | **Security** | TLS 1.3 for all traffic. Argon2 for password hashing. |
| NFR-04 | **Scalability** | Architecture must support 10,000 active users without re-architecting. |
| NFR-05 | **Extensibility** | Codebase must support adding "Doctor Portal" in Phase 2 without rewriting core logic. |

---

## 5. AI Requirements (Specific)

| ID | Requirement |
| :--- | :--- |
| AI-01 | Use **GPT-4o-mini** for summarization (cost-effective vs. quality). |
| AI-02 | Implement **Retrieval-Augmented Generation (RAG)** to feed medical context to the LLM. |
| AI-03 | Prompt must explicitly instruct the model: *"Do not diagnose. Only explain the numbers and values."* |
| AI-04 | Store `extracted_text` and `ai_summary` separately for audit trails. |

---

## 6. Security & Privacy Requirements

| ID | Requirement |
| :--- | :--- |
| SEC-01 | All HealthRecords must be encrypted **at rest** (AES-256). |
| SEC-02 | File uploads must be scanned for malware (basic antivirus check). |
| SEC-03 | User data shall never be shared with third parties without explicit consent. |
| SEC-04 | Implement rate limiting (100 requests/minute per user) to prevent abuse. |

---

## 7. Out of Scope (MVP Only)

**The following features are explicitly excluded from Version 1:**
- ❌ Doctor/Hospital Dashboards.
- ❌ Telemedicine / Video Consultations.
- ❌ Wearable Device Integration.
- ❌ Insurance Claims.
- ❌ Automated Disease Prediction.
- ❌ Mobile Native Apps (iOS/Android).
- ❌ Multi-language support beyond basic English/Hindi (future).

---

## 8. Acceptance Criteria for MVP Launch

To launch MVP, the system must pass:

1. All 5 features (Auth, Locker, AI, Reminder, QR) are fully functional.
2. AI summaries are accurate and contain the mandatory medical disclaimer.
3. Security audit passes (No plain-text passwords, no unencrypted PII).
4. The application runs successfully in a Docker container on a staging server.
5. 5 beta users (friends/family) can onboard and upload a report without guidance.

---

## 9. Technical Stack (Signed Off)

| Layer | Technology |
| :--- | :--- |
| **Backend** | Django 5 + Django REST Framework |
| **Frontend** | Next.js 14 + Tailwind CSS |
| **Database** | PostgreSQL 16 |
| **Cache** | Redis (for rate limiting & sessions) |
| **Storage** | AWS S3 / DigitalOcean Spaces |
| **AI** | OpenAI GPT-4o-mini + PyTesseract |
| **Infra** | Docker, Nginx, GitHub Actions (CI/CD) |

---

## 10. Signature

| Role | Name | Date |
| :--- | :--- | :--- |
| **Founder / Product Owner** | Swapnil Bawdane | 2026-07-02 |
| **Technical Advisor** | AI (ChatGPT) | 2026-07-02 |