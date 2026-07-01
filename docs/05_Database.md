# Database Design

## Entity Relationship Diagram
*(To be added)*

## Models
- **User**: Extends Django AbstractUser.
- **HealthRecord**: Links to User. Stores file_url, extracted_text, ai_summary.
- **MedicineReminder**: Links to User. Stores name, dosage, time.
- **EmergencyQRProfile**: One-to-One with User.
