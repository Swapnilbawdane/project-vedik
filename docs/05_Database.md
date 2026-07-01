# \# Database Design – Project Vedik

# 

# | \*\*Version\*\* | \*\*Date\*\* | \*\*Author\*\* | \*\*Status\*\* |

# | :--- | :--- | :--- | :--- |

# | 1.0 | 2026-07-02 | Swapnil Bawdane | Draft |

# 

# \---

# 

# \## 1. Purpose

# To define the data model for Project Vedik MVP. This document serves as the single source of truth for all database schema decisions, relationships, and constraints before any code is written.

# 

# \## 2. Database Choice

# \*\*PostgreSQL 16\*\*

# \- \*\*Reason:\*\* ACID compliance, robust JSONB support (for future flexibility), strong indexing capabilities, and excellent Django ORM integration.

# \- \*\*Alternative considered:\*\* SQLite (rejected for production due to concurrency limitations).

# 

# \## 3. Naming Conventions

# \- \*\*Tables:\*\* `snake\_case`, plural (e.g., `health\_records`).

# \- \*\*Columns:\*\* `snake\_case` (e.g., `full\_name`).

# \- \*\*Primary Keys:\*\* `id` (AutoField, BigInt for future scale).

# \- \*\*Foreign Keys:\*\* `{table}\_id` (e.g., `user\_id`).

# \- \*\*Timestamps:\*\* `created\_at` (auto\_now\_add) and `updated\_at` (auto\_now).

# 

# \## 4. Entity Relationship Diagram (ERD) 



┌──────────────┐ ┌─────────────────┐ ┌──────────────────┐

│ User │───────│ UserProfile │ │ EmergencyContact │

│──────────────│ 1:1 │─────────────────│ │──────────────────│

│ id │ │ user\_id (FK) │ │ id │

│ email │ │ full\_name │ │ profile\_id (FK) │

│ password │ │ phone │ │ name │

│ is\_verified │ │ date\_of\_birth │ │ relationship │

│ created\_at │ │ blood\_group │ │ phone │

└──────────────┘ └─────────────────┘ └──────────────────┘

│ 1

│

├───────────────┐

│ 1:N │ 1:1

▼ ▼

┌──────────────┐ ┌─────────────────┐

│ HealthRecord │ │EmergencyProfile │

│──────────────│ │─────────────────│

│ id │ │ user\_id (FK) │

│ user\_id (FK) │ │ blood\_group │

│ title │ │ allergies │

│ file\_url │ │ chronic\_diseases│

│ ocr\_text │ │ organ\_donor │

│ ai\_summary │ │ medical\_notes │

│ uploaded\_at │ └─────────────────┘

└──────────────┘

│

│

▼

┌──────────────┐ ┌──────────────┐ ┌──────────────┐

│MedicineRemind│ │AIConversation│ │ AuditLog │

│──────────────│ │──────────────│ │──────────────│

│ id │ │ id │ │ id │

│ user\_id (FK) │ │ user\_id (FK) │ │ user\_id (FK) │

│ name │ │ prompt │ │ action │

│ dosage │ │ response │ │ record\_id │

│ time\_of\_day │ │ provider │ │ ip\_address │

│ is\_active │ │ created\_at │ │ timestamp │

└──────────────┘ └──────────────┘ └──────────────┘





\---



\## 5. Tables Definition



\### 5.1 User (Authentication)

Stores core login credentials.



| Column | Type | Constraints | Description |

| :--- | :--- | :--- | :--- |

| `id` | BigAutoField | PK | Primary identifier. |

| `email` | EmailField | Unique, Indexed | Login credential. |

| `password` | CharField(128) | Not Null | Hashed password (Argon2). |

| `is\_verified` | BooleanField | Default: False | Email verification status. |

| `is\_active` | BooleanField | Default: True | Soft-delete for account deactivation. |

| `created\_at` | DateTimeField | Auto\_now\_add | Timestamp of registration. |

| `updated\_at` | DateTimeField | Auto\_now | Last profile update. |



\---



\### 5.2 UserProfile (User Details)

One-to-One with `User`. Holds demographic and personal health data.



| Column | Type | Constraints | Description |

| :--- | :--- | :--- | :--- |

| `id` | BigAutoField | PK | Primary identifier. |

| `user` | OneToOneField | FK to `User` | The owner. |

| `full\_name` | CharField(150) | Not Null | Legal/Preferred name. |

| `date\_of\_birth` | DateField | Nullable | For age calculation. |

| `gender` | CharField(10) | Choices: M/F/O | Demographic. |

| `blood\_group` | CharField(5) | Choices: A+/A-/... | Critical for emergencies. |

| `height` | FloatField | Nullable | In centimeters. |

| `weight` | FloatField | Nullable | In kilograms. |

| `phone` | CharField(15) | Unique | Primary contact. |

| `address` | TextField | Nullable | Residential address. |

| `language` | CharField(10) | Default: 'en' | UI language preference. |

| `profile\_photo` | URLField | Nullable | S3 URL to profile picture. |



\---



\### 5.3 HealthRecord (Digital Locker)

Stores uploaded medical reports and AI-generated summaries.



| Column | Type | Constraints | Description |

| :--- | :--- | :--- | :--- |

| `id` | BigAutoField | PK | Primary identifier. |

| `user` | ForeignKey | FK to `User`, Indexed | Owner of the record. |

| `title` | CharField(200) | Not Null | User-provided or extracted title. |

| `category` | CharField(20) | Choices: Prescription, Lab, Scan, Discharge | Type of document. |

| `hospital\_name` | CharField(200) | Nullable | Source hospital/clinic. |

| `doctor\_name` | CharField(200) | Nullable | Attending doctor. |

| `record\_date` | DateField | Nullable | Date the report was issued. |

| `file\_url` | URLField(500) | Not Null | S3/R2 path to the uploaded file. |

| `ocr\_text` | TextField | Nullable | Raw extracted text from image/PDF. |

| `ai\_summary` | TextField | Nullable | Simplified LLM-generated summary. |

| `status` | CharField(20) | Default: 'processing' | pending/processing/completed/failed. |

| `created\_at` | DateTimeField | Auto\_now\_add, Indexed | Upload timestamp. |



\---



\### 5.4 MedicineReminder

Tracks user medications and schedules.



| Column | Type | Constraints | Description |

| :--- | :--- | :--- | :--- |

| `id` | BigAutoField | PK | Primary identifier. |

| `user` | ForeignKey | FK to `User`, Indexed | Owner. |

| `medicine\_name` | CharField(200) | Not Null | Name (e.g., Metformin). |

| `dosage` | CharField(50) | Not Null | e.g., 500mg. |

| `frequency` | CharField(50) | Not Null | e.g., Twice Daily. |

| `time\_of\_day` | TimeField | Not Null | Scheduled time (e.g., 09:00). |

| `notes` | TextField | Nullable | Special instructions (with food, etc.). |

| `is\_active` | BooleanField | Default: True | Toggle reminders On/Off. |

| `start\_date` | DateField | Auto\_now\_add | When the reminder starts. |

| `end\_date` | DateField | Nullable | Optional end date. |



\---



\### 5.5 EmergencyProfile

Contains critical medical data for first responders.



| Column | Type | Constraints | Description |

| :--- | :--- | :--- | :--- |

| `id` | BigAutoField | PK | Primary identifier. |

| `user` | OneToOneField | FK to `User` | Owner. |

| `blood\_group` | CharField(5) | Not Null | Critical for transfusions. |

| `allergies` | TextField | Nullable | e.g., Penicillin, Peanuts. |

| `chronic\_diseases` | TextField | Nullable | e.g., Type 2 Diabetes. |

| `current\_medications` | TextField | Nullable | Quick list for emergencies. |

| `organ\_donor` | BooleanField | Default: False | Organ donation status. |

| `medical\_notes` | TextField | Nullable | Additional context for paramedics. |



\---



\### 5.6 EmergencyContact

One EmergencyProfile can have multiple contacts.



| Column | Type | Constraints | Description |

| :--- | :--- | :--- | :--- |

| `id` | BigAutoField | PK | Primary identifier. |

| `profile` | ForeignKey | FK to `EmergencyProfile`, Indexed | Parent profile. |

| `name` | CharField(100) | Not Null | Contact's full name. |

| `relationship` | CharField(50) | Not Null | e.g., Spouse, Parent. |

| `phone` | CharField(15) | Not Null | Primary contact number. |



\---



\### 5.7 AIConversation (Audit \& Analytics)

Logs every interaction with the AI to track performance and improve prompts.



| Column | Type | Constraints | Description |

| :--- | :--- | :--- | :--- |

| `id` | BigAutoField | PK | Primary identifier. |

| `user` | ForeignKey | FK to `User`, Indexed | Who asked the question. |

| `prompt` | TextField | Not Null | The user's query/context. |

| `response` | TextField | Not Null | The AI's full response. |

| `provider` | CharField(20) | Default: 'openai' | Model provider used. |

| `model` | CharField(20) | Nullable | Specific model (e.g., gpt-4o). |

| `tokens\_used` | IntegerField | Default: 0 | Cost tracking. |

| `created\_at` | DateTimeField | Auto\_now\_add, Indexed | Timestamp. |



\---



\### 5.8 AuditLog (Security \& Compliance)

Immutable log of all significant user actions. Required for DPDP compliance.



| Column | Type | Constraints | Description |

| :--- | :--- | :--- | :--- |

| `id` | BigAutoField | PK | Primary identifier. |

| `user` | ForeignKey | FK to `User`, Indexed | Who performed the action. |

| `action` | CharField(50) | Not Null | e.g., 'UPLOAD', 'DELETE', 'VIEW', 'EXPORT', 'LOGIN'. |

| `record\_id` | IntegerField | Nullable | ID of the HealthRecord affected. |

| `ip\_address` | GenericIPAddressField | Nullable | Request source IP. |

| `user\_agent` | TextField | Nullable | Browser/Device info. |

| `timestamp` | DateTimeField | Auto\_now\_add, Indexed | When the action occurred. |



\---



\## 6. Constraints \& Validation

\- \*\*Unique Constraints:\*\* `User.email`, `UserProfile.phone`.

\- \*\*Check Constraints:\*\* Ensure `blood\_group` is one of the valid types.

\- \*\*Cascade Rules:\*\* `ON DELETE CASCADE` for User → HealthRecord/AuditLog (GDPR/DPDP compliance for account deletion).



\---



\## 7. Indexing Strategy

To keep the app fast at 10,000 users:



| Table | Column | Index Type | Rationale |

| :--- | :--- | :--- | :--- |

| `User` | `email` | B-Tree | Fast login queries. |

| `HealthRecord` | `user\_id`, `created\_at` | Composite | Fast retrieval of a user's recent records. |

| `MedicineReminder` | `user\_id`, `is\_active`, `time\_of\_day` | Composite | Efficient cron jobs for reminders. |

| `AuditLog` | `user\_id`, `timestamp` | Composite | Fast audit trail retrieval. |



\---



\## 8. Future Tables (Version 2+)

\*Not planned for MVP, but these will extend the schema:\*

\- `Doctor` – For telemedicine.

\- `Appointment` – Booking schedule.

\- `Hospital` – Facility details.

\- `WearableData` – Heart rate, steps from devices.

\- `Insurance` – Policy details.







