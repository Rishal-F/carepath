# CAREPATH - Requirements Document

## 1. Executive Summary

CAREPATH is an AI-powered prescription adherence system that helps patients follow doctor prescriptions correctly after consultation. The system converts prescriptions into understandable instructions, tracks completion, and sends reminders.

**Key Principle:** CAREPATH does NOT diagnose diseases or provide medical advice. It only assists with prescription adherence.

## 2. Functional Requirements

### 2.1 User Management

#### FR-1: User Authentication
- Users must register with email and password
- Support two user roles: Patient and Hospital Staff
- Implement secure password storage (bcrypt/Argon2)
- Support password reset via email
- Session management with JWT tokens
- Multi-factor authentication (MFA) optional

#### FR-2: User Profiles
- Patients: Name, age, contact info, medical history
- Hospital Staff: Name, hospital affiliation, credentials
- Profile editing capabilities
- Privacy settings

### 2.2 Prescription Processing

#### FR-3: Prescription Upload
- Accept image formats: JPG, PNG, PDF
- Maximum file size: 10MB
- Image preview before submission
- Support multiple prescriptions per patient
- Store original prescription images securely

#### FR-4: AI Extraction
- Extract medicine names and dosages
- Identify timing instructions (morning, evening, after meals)
- Extract lab test requirements with due dates
- Identify follow-up appointment dates
- Extract doctor information
- Confidence score for each extracted field
- Manual correction interface for low-confidence extractions

#### FR-5: Data Validation
- Validate medicine names against drug database
- Check for drug interactions
- Verify dosage ranges
- Flag unusual prescriptions for review

### 2.3 Treatment Plan Management

#### FR-6: Simplified Instructions
- Convert medical jargon to plain language
- Generate daily routines (morning, afternoon, evening)
- Create visual medication schedules
- Support multiple languages (English, Spanish, Hindi)

#### FR-7: Task Checklist
- Daily task list generation
- Mark tasks as complete/incomplete
- Track completion history
- Sync across devices

#### FR-8: Adherence Risk Assessment
- Calculate risk level: Low, Medium, High
- Risk factors:
  - Number of medicines (>3 = Medium)
  - Follow-up urgency (<5 days = High)
  - Test deadlines (<3 days = High)
  - Missed doses history
  - Complex medication schedules
- Update risk level dynamically

### 2.4 Reminder System

#### FR-9: Notifications
- Push notifications for mobile devices
- Email reminders
- SMS reminders (optional)
- Configurable reminder times
- Snooze functionality
- Escalation for repeated misses

#### FR-10: Reminder Types
- Medicine dose reminders
- Lab test reminders (3 days, 1 day, same day)
- Follow-up appointment reminders (7 days, 3 days, 1 day)
- Prescription refill reminders

### 2.5 Hospital Dashboard

#### FR-11: Patient Monitoring
- List all patients with current prescriptions
- Filter by risk level
- Search by patient name/ID
- View patient adherence history
- Export patient reports

#### FR-12: Alert Management
- Real-time alerts for high-risk patients
- Missed medication alerts
- Overdue test alerts
- Overdue follow-up alerts
- Alert acknowledgment system

#### FR-13: Analytics
- Adherence rate statistics
- Risk distribution charts
- Trend analysis over time
- Hospital-wide metrics
- Individual patient trends

### 2.6 Mobile Application

#### FR-14: Mobile Features
- Native iOS and Android apps
- Offline mode for viewing instructions
- Camera integration for prescription upload
- Push notification support
- Biometric authentication

## 3. Non-Functional Requirements

### 3.1 Performance

#### NFR-1: Response Time
- Page load time: <2 seconds
- API response time: <500ms (95th percentile)
- Image upload processing: <10 seconds
- AI extraction: <30 seconds

#### NFR-2: Scalability
- Support 100,000 concurrent users
- Handle 1 million prescriptions per month
- Auto-scaling based on load
- Database read replicas for performance

### 3.2 Security

#### NFR-3: Data Protection
- HIPAA compliance for patient data
- End-to-end encryption for data in transit (TLS 1.3)
- Encryption at rest (AES-256)
- Regular security audits
- Penetration testing quarterly

#### NFR-4: Access Control
- Role-based access control (RBAC)
- Audit logging for all data access
- IP whitelisting for hospital staff
- Session timeout after 30 minutes of inactivity

#### NFR-5: Privacy
- GDPR compliance
- Data anonymization for analytics
- Right to be forgotten implementation
- Consent management
- Data retention policies (7 years for medical records)

### 3.3 Reliability

#### NFR-6: Availability
- 99.9% uptime SLA
- Automated failover
- Multi-region deployment
- Regular backups (hourly incremental, daily full)
- Disaster recovery plan with RTO <4 hours, RPO <1 hour

#### NFR-7: Data Integrity
- Database transactions with ACID properties
- Data validation at all layers
- Checksums for file uploads
- Audit trails for all modifications

### 3.4 Usability

#### NFR-8: User Experience
- Mobile-first responsive design
- Accessibility compliance (WCAG 2.1 AA)
- Support for screen readers
- Keyboard navigation
- High contrast mode

#### NFR-9: Internationalization
- Support for multiple languages
- Localized date/time formats
- Currency localization
- Right-to-left language support

### 3.5 Maintainability

#### NFR-10: Code Quality
- Automated testing (unit, integration, e2e)
- Code coverage >80%
- CI/CD pipeline
- Infrastructure as Code (IaC)
- Comprehensive documentation

#### NFR-11: Monitoring
- Application performance monitoring (APM)
- Error tracking and alerting
- User analytics
- Infrastructure monitoring
- Log aggregation and analysis

## 4. Technical Requirements

### 4.1 AWS Services

#### TR-1: Compute
- AWS Lambda for serverless functions
- Amazon ECS/EKS for containerized services
- AWS Fargate for container orchestration

#### TR-2: Storage
- Amazon S3 for prescription images
- Amazon RDS (PostgreSQL) for relational data
- Amazon DynamoDB for session management
- Amazon ElastiCache (Redis) for caching

#### TR-3: AI/ML
- Amazon Textract for OCR
- Amazon Comprehend Medical for entity extraction
- Amazon SageMaker for custom ML models
- Amazon Rekognition for image validation

#### TR-4: Messaging
- Amazon SNS for push notifications
- Amazon SES for email
- Amazon EventBridge for event-driven architecture
- Amazon SQS for message queuing

#### TR-5: Security
- AWS IAM for access management
- AWS KMS for encryption key management
- AWS Secrets Manager for credentials
- AWS WAF for web application firewall
- AWS Shield for DDoS protection

#### TR-6: Monitoring
- Amazon CloudWatch for logging and metrics
- AWS X-Ray for distributed tracing
- AWS CloudTrail for audit logs

#### TR-7: Networking
- Amazon VPC for network isolation
- Amazon CloudFront for CDN
- AWS Route 53 for DNS
- Application Load Balancer

### 4.2 Third-Party Integrations

#### TR-8: External Services
- Twilio for SMS notifications
- Firebase Cloud Messaging for mobile push
- Stripe for payment processing (future)
- Drug interaction database API
- Pharmacy integration APIs (future)

## 5. Compliance Requirements

### CR-1: Healthcare Regulations
- HIPAA compliance (US)
- GDPR compliance (EU)
- HITECH Act compliance
- FDA guidelines for medical software (if applicable)

### CR-2: Data Residency
- Store patient data in region-specific locations
- Comply with local data protection laws
- Cross-border data transfer agreements

## 6. User Stories

### Patient User Stories

**US-1:** As a patient, I want to upload my prescription image so that I can get simplified instructions.

**US-2:** As a patient, I want to see my daily medication schedule so that I know when to take each medicine.

**US-3:** As a patient, I want to receive reminders so that I don't forget to take my medicines.

**US-4:** As a patient, I want to mark tasks as complete so that I can track my adherence.

**US-5:** As a patient, I want to view my adherence history so that I can see my progress.

### Hospital Staff User Stories

**US-6:** As hospital staff, I want to see all high-risk patients so that I can prioritize interventions.

**US-7:** As hospital staff, I want to receive alerts for patients with missed medications so that I can follow up.

**US-8:** As hospital staff, I want to view adherence statistics so that I can measure program effectiveness.

**US-9:** As hospital staff, I want to export patient reports so that I can share with doctors.

## 7. Constraints

### Technical Constraints
- Must use AWS cloud infrastructure
- Must support modern browsers (Chrome, Firefox, Safari, Edge - last 2 versions)
- Mobile apps must support iOS 14+ and Android 10+

### Business Constraints
- Initial launch in US market only
- Budget: $50,000 for initial development
- Timeline: 6 months to MVP
- Team size: 5-7 developers

### Regulatory Constraints
- Must obtain HIPAA compliance certification before launch
- Must have legal review of terms of service
- Must have medical advisory board review

## 8. Assumptions

- Patients have smartphones with camera capabilities
- Prescriptions are in English (initial version)
- Internet connectivity is available for core features
- Hospitals have existing patient management systems
- Doctors are willing to recommend the app to patients

## 9. Dependencies

- AWS account with appropriate service limits
- Third-party API access (Textract, Comprehend Medical)
- SMS gateway provider contract
- Email service provider
- Drug database licensing
- Legal and compliance team availability
- Medical advisory board for validation

## 10. Success Metrics

### Product Metrics
- User adoption: 10,000 active users in first 6 months
- Prescription processing accuracy: >95%
- User retention: >60% after 3 months
- Average adherence improvement: >30%

### Technical Metrics
- System uptime: >99.9%
- API response time: <500ms (p95)
- Error rate: <0.1%
- Mobile app crash rate: <1%

### Business Metrics
- Customer satisfaction score: >4.5/5
- Net Promoter Score (NPS): >50
- Hospital partnership: 10+ hospitals in first year
- Cost per user: <$5/month
