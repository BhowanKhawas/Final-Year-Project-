# Remote-First Triage & Virtual Enrolment System
**Software Engineering Specification & System Design Document**

* **Author:** Bhowan Khawas
* **Supervisor:** Dr. Sameena Naaz
* **Institution:** University of Roehampton
* **Project Repository:** `github.com/Bhowankhawas/Final-Year-Project-`

---

## Contents

1. **Technical Components and Design**
   * Project Description
   * Technical Infrastructure (Front-End, Back-End, Database & Cache, Predictive & Simulation Engine, DevOps)
2. **User Personas**
   * Persona 1 — Aarav Sharma (New International Applicant — No Student ID Yet)
   * Persona 2 — Sarah Jenkins (Enrolment & Admissions Support Officer)
   * Persona 3 — David Okafor (Returning Student / Final Compliance Check)
3. **Project Documentation**
   * Application Features & 5-Stage Enrolment Pipeline
   * User Stories (Onboarding, 5-Stage Triage, Live Chat & $M/M/c$, Physical QR Slots, Staff Operations)
4. **System Specifications & Architecture Diagrams**
   * Use Case Diagram
   * End-to-End Enrolment & Triage Flowchart
   * Sequence Diagrams (OTP Login, Triage & Live Chat, Stage Approval & Physical Slot Escalation)
   * Entity-Relationship Diagram (ERD)
   * Physical Data Model (PostgreSQL Schema)
   * Class Diagram
5. **Colour Scheme, Typography & Wireframes**
   * Brand Palette & Accessible Typography
   * Screen-by-Screen Wireframes (All 7 Web Pages)
6. **Governance, Ethical Considerations & Project Management**
   * Development Code of Conduct
   * Legal, Ethical & Professional Standards (UK GDPR, WCAG 2.1 AA, AI Disclosure)
   * Supervisor Meeting Log & Sprint Task Tracking

---

## 1. Technical Components and Design

### Project Description
The **Remote-First Triage & Virtual Enrolment System** is a Progressive Web Application (PWA) designed to eliminate physical overcrowding, uncertain waiting times, and administrative bottlenecks during peak university enrolment at the University of Roehampton. Traditional campus enrolment forces every applicant and returning student to stand in physical lines across multiple departments, even when their queries or document checks can be resolved remotely.

Guided by supervisor feedback from Dr. Sameena Naaz, the system operates as a **Chat-First, Two-Stage Funnel** structured around the university's five ordered enrolment stages:
1. **Immigration First Process** *(Initial visa, CAS, passport, and right-to-study verification)*
2. **Fee** *(Tuition deposit verification, sponsorship confirmation, or payment plan clearance)*
3. **Admission** *(Final academic/administrative enrolment sign-off and Student ID generation)*
4. **Card Collection** *(Scheduled physical pickup of the university Student ID card)*
5. **Immigration Last Submission** *(Post-arrival compliance submission, e.g., BRP/eVisa share code)*

New applicants who do not yet possess a university Student ID authenticate via **Email or Phone OTP** to open a temporary guest session, while returning students sign in via **Student ID / SSO**. Students interact first with a lightweight **rule-based triage bot** that answers FAQs and collects required document uploads before routing complex or approval-requiring cases into a **real-time Socket.io staff chat queue**. Live chat wait times are estimated per department using an **$M/M/c$ queueing model (Erlang C + Little's Law)** paired with a **Cold-Start Hybrid Estimator** that calibrates against recorded transaction durations. Physical campus attendance is eliminated for routine cases and restricted strictly to **fixed 15-minute appointment windows with scannable QR passes** for post-admission ID Card Collection or staff-escalated physical document checks.

---

### Technical Infrastructure

#### Front-End Technology
* **React (Progressive Web App - PWA):** Component-based, mobile-first single-page application installable on student smartphones with offline QR pass caching.
* **Tailwind CSS / Responsive UI:** Enforces WCAG 2.1 AA colour contrast, keyboard accessibility, and low-bandwidth performance for international students arriving with limited mobile data.
* **Socket.io Client:** Maintains persistent WebSocket connections for sub-2-second live chat messaging, queue position updates, and stage status transitions.

#### Back-End Technology
* **Node.js & Express.js:** RESTful API layer handling OTP generation/verification, JWT session management, document upload validation, stage progression checks, and fixed-slot booking.
* **Socket.io Real-Time Core:** Isolates real-time traffic into dedicated rooms (`chat:{ticketId}`, `queue:{stage}`, and `campus:display`) to prevent cross-department broadcast noise.

#### Database & Caching Solution
* **PostgreSQL:** Primary relational database enforcing referential integrity, nullable `student_id` support for pre-enrolment applicants, single-active-ticket concurrency constraints, and full audit/service-time logging (`created_at`, `called_at`, `service_started_at`, `completed_at`).
* **Redis:** High-speed in-memory store managing short-lived OTP codes, API rate limiting (anti-spam protection), and live active staff agent counts ($c_i$) per enrolment stage.

#### Predictive Queueing & Simulation Engine
* **$M/M/c$ + Cold-Start Hybrid Estimator:** Computes per-stage arrival rates ($\lambda_i$), effective service rates ($\mu_i = 1 / \bar{S}_{\text{eff}}$), and Erlang C waiting probabilities ($P_W$) to display accurate chat wait times from Day 1 while blending live historical service durations as tickets complete.
* **Python SimPy:** Discrete-event simulation environment used to benchmark traditional physical walk-in queues against pure virtual queues and this remote-first chat triage + fixed-slot model.

#### DevOps & Development Environment
* **Docker & Docker Compose:** Containerizes the React client, Node/Express server, PostgreSQL database, and Redis cache for reproducible local development and deployment.
* **Git & CI/CD Workflow:** Feature-branch workflow on GitHub (`github.com/Bhowankhawas/Final-Year-Project-`) with automated linting, unit/integration testing, and pull-request checks.

---

## 2. User Personas

### Persona 1 — Aarav Sharma (New International Applicant)
* **Role:** Incoming MSc Computing Student ("The Pre-Enrolment Applicant")
* **Demographics:** 22 years old | Newly arrived in London | Does not have a Student ID yet
* **Bio:** Aarav has just arrived in the UK with his passport, CAS letter, and tuition deposit receipt. Because he has not completed enrolment yet, he does not have university SSO credentials. He wants to verify his immigration documents and fee status quickly without spending hours standing in crowded campus halls.
* **End Goals:**
  * Log in easily using his email or UK/international phone number without needing a Student ID.
  * Upload his passport/visa and fee receipt online and chat with staff to complete Steps 1–3 (*Immigration First $\rightarrow$ Fee $\rightarrow$ Admission*).
  * Receive his new Student ID digitally and book a guaranteed 15-minute slot to pick up his physical ID card.
* **Pain Points:**
  * Confusion about which order to visit Immigration, Finance, and Admissions.
  * Limited mobile data on arrival, making offline QR pass saving essential.
  * Anxiety from waiting in long physical lines without knowing how long it will take.
* **Scenario:** Aarav opens the web app on his phone, verifies via a 6-digit email OTP, completes the *Immigration First* triage bot checklist, uploads his CAS and passport, and chats live with an immigration officer who approves Stage 1 remotely.

### Persona 2 — Sarah Jenkins (Enrolment & Admissions Support Officer)
* **Role:** University Registry & Enrolment Staff ("The Triage & Escalation Handler")
* **Demographics:** 34 years old | Registry Operations Team | Works across online chat and escalation desks
* **Bio:** Sarah manages hundreds of student enrolment queries daily during September welcome week. Previously, she spent half her day turning away students who came to the wrong counter or forgot required documents, while physical lines blocked the corridor.
* **End Goals:**
  * Review pre-uploaded student documents inside a unified chat workspace before approving a stage.
  * Issue Student IDs digitally upon completing the *Admission* stage and unlock *Card Collection* slot booking.
  * Escalate only genuinely complex cases (e.g., unclear original passport/visa scans) to a fixed 15-minute physical appointment slot.
* **Pain Points:**
  * Repetitive FAQ questions clogging up live queues.
  * Unscheduled walk-in crowds creating stressful bottlenecks at physical counters.
* **Scenario:** Sarah toggles her status to `Available` in the Staff Workspace, reviews Aarav's uploaded documents in chat, approves his *Admission* stage, generates his Student ID, and unlocks his *Card Collection* slot—all without Aarav stepping into a queue.

### Persona 3 — David Okafor (Returning Student / Post-Arrival Compliance)
* **Role:** 2nd-Year BSc Business Student ("The Returning & Compliance User")
* **Demographics:** 20 years old | Returning Student with existing Student ID | Needs Fee & Immigration Last Submission
* **Bio:** David already has his Student ID card from last year, so he skips *Card Collection*, but he needs to confirm his tuition instalment and submit his updated eVisa share code for *Immigration Last Submission*.
* **End Goals:**
  * Sign in directly with his Student ID/SSO and jump straight to his pending stages.
  * Submit his eVisa share code online without missing lectures.
* **Scenario:** David signs in via SSO, sees Stages 1, 3, and 4 marked complete, resolves his *Fee* query via Finance live chat, and uploads his eVisa share code in *Immigration Last Submission*.

---

## 3. Project Documentation

### Application Features & 5-Stage Enrolment Pipeline

| Stage # | Enrolment Stage | Primary Channel | Core Functionality & Business Rules |
| :--- | :--- | :--- | :--- |
| **1** | **Immigration First Process** | Online Triage + Live Chat *(Physical Slot if Escalated)* | Guided bot checks visa/CAS/passport readiness; student uploads scans; staff verify in chat (`IMM-xxx`). Escalates to a fixed physical slot only if original document inspection is required. |
| **2** | **Fee** | Online Triage + Live Chat *(Physical Slot if Escalated)* | Checks deposit/tuition payment or sponsor letter (`FIN-xxx`). Unresolved finance holds route to Finance chat or a scheduled physical slot. |
| **3** | **Admission** | Online Live Chat & Approval | Final administrative check once Stages 1 & 2 clear (`ADM-xxx`). Staff approve enrolment and issue/activate the official **Student ID**. |
| **4** | **Card Collection** | **Fixed 15-Min Physical Slot + QR Pass** | Unlocked once *Admission* is complete and Student ID is issued. Student books a fixed time slot (`IDC-xxx`) and scans their QR pass at the ID desk. |
| **5** | **Immigration Last Submission** | Online Upload + Live Chat *(Physical Slot if Escalated)* | Post-arrival compliance check (BRP/eVisa share code/UK arrival stamp). Completed remotely via upload/chat or via scheduled physical slot if flagged. |

#### Cross-Cutting Platform Features
* **Dual Onboarding (OTP Guest & Student SSO):** New applicants verify via 4/6-digit Email/Phone OTP; returning students use Student ID/SSO.
* **Single-Active-Ticket Enforcement:** Database-level rule ensuring one active chat or physical appointment ticket per student at a time, with a **Cancel / Leave Queue** button to prevent accidental lockouts.
* **$M/M/c$ + Cold-Start Wait Estimator:** Displays live chat response wait times per department using Erlang C and rolling service durations (`completed_at - service_started_at`).
* **Offline-Ready QR Appointment Passes:** High-contrast downloadable QR code + 4-digit backup PIN for physical ID collection and escalated visits.
* **Staff Workspace & Campus Check-In Display:** Real-time staff console for chat, document review, stage sign-off, and physical slot escalation, paired with a desk QR scanner and scheduled slot board.

---

### User Stories

#### Onboarding & Authentication
1. **New Applicant OTP Login:** *As a new applicant without a Student ID, I want to log in using my email or phone number with a one-time password (OTP), so that I can securely begin my enrolment without waiting for university IT credentials.*
2. **Returning Student Sign-In:** *As a returning student, I want to sign in using my Student ID/SSO, so that my existing profile and completed stages load automatically.*

#### 5-Stage Pipeline & Guided Triage Bot
3. **5-Stage Progress Visibility:** *As a student, I want to see my real-time status across Immigration First Process, Fee, Admission, Card Collection, and Immigration Last Submission, so that I always know what step comes next.*
4. **Rule-Based Triage & Document Upload:** *As a student entering a stage, I want a guided triage bot to answer common FAQs and let me upload required documents beforehand, so that staff can process my case quickly.*

#### Live Chat & $M/M/c$ Wait Estimation
5. **Real-Time Staff Chat:** *As a student needing human review, I want to chat live with department staff and share documents over Socket.io, so that my enrolment can be completed remotely.*
6. **Predictive Wait Time & Single-Ticket Control:** *As a student waiting in an online chat queue, I want to see my queue position, estimated wait time, and a cancel button, so that I have full transparency and can switch sections if needed.*

#### Fixed-Slot Physical Appointments & QR Pass
7. **Post-Admission ID Card Slot Booking:** *As a newly admitted student with a generated Student ID, I want to book a fixed 15-minute physical appointment slot for Card Collection and receive a downloadable QR pass, so that I do not have to stand in an unscheduled line.*
8. **Escalated Physical Verification:** *As a student whose documents require in-person inspection, I want staff to escalate my chat into a scheduled physical appointment with a QR pass, so that I know the exact time and desk to visit.*

#### Staff & Campus Operations
9. **Staff Triage, Approval & Escalation:** *As a staff member, I want to review uploaded documents, approve stages, issue Student IDs at Admission, or escalate complex tickets to a fixed physical slot, so that campus footfall stays controlled.*
10. **Desk QR Check-In & Service Logging:** *As campus desk staff, I want to scan student QR passes on arrival to log service start and completion times automatically, so that queue analytics and $M/M/c$ estimates stay accurate.*

---

## 4. System Specifications & Architecture Diagrams

### Use Case Diagram

```mermaid
flowchart LR
    Guest([New Applicant / OTP Guest])
    Student([Authenticated Student])
    Staff([Enrolment / Finance / Immigration Staff])
    Desk([Campus Desk / Display Operator])

    subgraph System["Remote-First Virtual Enrolment System"]
        UC1((Verify via Email/Phone OTP))
        UC2((Login via Student ID / SSO))
        UC3((View 5-Stage Enrolment Hub))
        UC4((Complete Rule-Based Triage & Upload Docs))
        UC5((Join Live Staff Chat & Track M/M/c Wait))
        UC6((Cancel / Leave Active Queue))
        UC7((Book Fixed ID Card Collection Slot))
        UC8((Download / Present QR Appointment Pass))
        UC9((Review Docs & Chat with Student))
        UC10((Approve Stage & Issue Student ID))
        UC11((Escalate Case to Fixed Physical Slot))
        UC12((Toggle Agent Availability Status))
        UC13((Scan QR Pass & Log Service Timestamps))
    end

    Guest --> UC1
    Guest --> UC3
    Guest --> UC4
    Guest --> UC5
    Guest --> UC6

    Student --> UC2
    Student --> UC3
    Student --> UC4
    Student --> UC5
    Student --> UC6
    Student --> UC7
    Student --> UC8

    Staff --> UC9
    Staff --> UC10
    Staff --> UC11
    Staff --> UC12

    Desk --> UC13
```

---

### End-to-End Enrolment & Triage Flowchart

```mermaid
flowchart TD
    Start([Student Opens PWA]) --> HasID{Has Student ID?}
    HasID -- No --> OTP[Enter Email/Phone & Verify OTP]
    HasID -- Yes --> SSO[Sign In via Student ID / SSO]
    OTP --> Hub[5-Stage Enrolment Pipeline Hub]
    SSO --> Hub

    Hub --> SelectStage[Select Current Active Stage:\n1. Immigration First -> 2. Fee -> 3. Admission -> 4. Card Collection -> 5. Immigration Last]
    SelectStage --> IsCard{Is Stage 4:\nCard Collection?}

    IsCard -- Yes --> BookSlot[Book Fixed 15-Min Physical Slot\n& Generate QR Pass]
    BookSlot --> CampusVisit[Arrive at Scheduled Slot & Scan QR at Desk]
    CampusVisit --> NextStage{More Stages\nRemaining?}

    IsCard -- No --> Bot[Rule-Based Triage Bot:\nFAQs & Document Upload Checklist]
    Bot --> ResolvedByBot{Resolved by\nSelf-Service FAQ?}
    ResolvedByBot -- Yes --> Hub
    ResolvedByBot -- No --> CheckLock{Already Has\nActive Ticket?}
    CheckLock -- Yes --> ActiveView[Redirect to Active Chat / Pass]
    CheckLock -- No --> JoinChat[Join Stage Chat Queue\nCompute M/M/c Wait Estimate]

    JoinChat --> LiveChat[Socket.io Live Chat & Staff Document Review]
    LiveChat --> Outcome{Staff Resolution\nDecision}

    Outcome -- Approved Online --> CompleteStage[Mark Stage Completed\nIf Stage 3 Admission: Generate Student ID]
    CompleteStage --> NextStage

    Outcome -- Physical Check Needed --> Escalate[Escalate to Fixed 15-Min Physical Slot\nIssue Section Ticket + QR Pass]
    Escalate --> CampusVisit

    NextStage -- Yes --> Hub
    NextStage -- No --> Done([Enrolment Fully Completed])
```

---

### Sequence Diagrams

#### A. OTP Onboarding, Guided Triage & Live Chat Queue Entry

```mermaid
sequenceDiagram
    actor Applicant as New Applicant
    participant PWA as React PWA
    participant API as Node/Express API
    participant Redis as Redis Cache
    participant DB as PostgreSQL
    participant Socket as Socket.io Server

    Applicant->>PWA: Enter Email/Phone & Request OTP
    PWA->>API: POST /api/auth/otp/request
    API->>Redis: SET otp:{contact} (TTL 5m)
    API-->>Applicant: Send 6-Digit OTP (Email/SMS)

    Applicant->>PWA: Submit 6-Digit OTP
    PWA->>API: POST /api/auth/otp/verify
    API->>Redis: GET & DEL otp:{contact}
    API->>DB: INSERT/SELECT users (student_id = NULL, role = 'applicant')
    API-->>PWA: Return Guest JWT + 5-Stage Status

    Applicant->>PWA: Complete Triage Bot & Upload Passport/CAS
    PWA->>API: POST /api/tickets (stage = 'IMMIGRATION_FIRST', docs)
    API->>DB: Verify no active ticket exists (1-ticket lock)
    API->>DB: INSERT INTO tickets (status = 'waiting', channel = 'online_chat')
    API->>DB: Calculate M/M/c + Cold-Start Wait Estimate
    API-->>PWA: Return Ticket (IMM-014) + Estimated Wait
    PWA->>Socket: JOIN room chat:IMM-014 & queue:IMMIGRATION_FIRST
    Socket-->>PWA: Broadcast Live Queue Position & Wait Time
```

#### B. Staff Chat Approval, Student ID Issuance & Physical Slot Escalation

```mermaid
sequenceDiagram
    actor Staff as Enrolment Staff
    participant StaffUI as Staff Workspace
    participant API as Node/Express API
    participant DB as PostgreSQL
    participant Socket as Socket.io Server
    actor Student as Student PWA

    Staff->>StaffUI: Click "Accept Next Chat"
    StaffUI->>API: POST /api/staff/tickets/IMM-014/start
    API->>DB: UPDATE tickets SET status='in_service', service_started_at=NOW()
    API->>Socket: Emit chat_started to chat:IMM-014

    Staff->>StaffUI: Inspect Uploaded Docs & Chat with Student
    alt Issue Resolved Online
        Staff->>StaffUI: Click "Approve Stage"
        StaffUI->>API: POST /api/staff/tickets/IMM-014/complete
        API->>DB: UPDATE tickets SET status='completed', completed_at=NOW()
        API->>DB: UPDATE enrolment_stages SET status='completed' (Unlock Stage 2: Fee)
        API->>Socket: Emit stage_updated to Student
        Socket-->>Student: Update 5-Stage Hub (Stage 1 Done, Stage 2 Unlocked)
    else Physical Verification Required
        Staff->>StaffUI: Click "Escalate to Physical Slot" (Select 10:30-10:45 AM)
        StaffUI->>API: POST /api/staff/tickets/IMM-014/escalate
        API->>DB: UPDATE slots SET booked_count = booked_count + 1
        API->>DB: UPDATE tickets SET channel='physical_visit', slot_id=..., qr_token=...
        API->>Socket: Emit physical_pass_issued to Student
        Socket-->>Student: Display Fixed Appointment Window & Scannable QR Pass
    end
```

---

### Entity-Relationship Diagram (ERD)

```mermaid
erDiagram
    USERS ||--o{ ENROLMENT_STAGES : tracks
    USERS ||--o{ TICKETS : raises
    USERS ||--o{ DOCUMENTS : uploads
    USERS ||--o{ AUDIT_LOG : triggers
    SECTIONS ||--o{ TICKETS : categorizes
    SECTIONS ||--o{ SLOTS : allocates
    SLOTS ||--o{ TICKETS : schedules
    TICKETS ||--o{ CHAT_MESSAGES : contains
    TICKETS ||--o{ DOCUMENTS : attaches

    USERS {
        uuid user_id PK
        varchar student_id UK "Nullable until Admission"
        varchar applicant_ref UK
        varchar full_name
        varchar email UK
        varchar phone
        varchar role "applicant | student | staff | admin"
        boolean is_available "For staff agents (c)"
        timestamptz created_at
    }

    ENROLMENT_STAGES {
        uuid stage_progress_id PK
        uuid user_id FK
        varchar stage_name "IMMIGRATION_FIRST | FEE | ADMISSION | CARD_COLLECTION | IMMIGRATION_LAST"
        int stage_order
        varchar status "locked | active | scheduled | completed"
        timestamptz completed_at
    }

    SECTIONS {
        uuid section_id PK
        varchar code "IMM | FIN | ADM | IDC"
        varchar name
        int default_service_sec "Cold-start baseline S_default"
    }

    SLOTS {
        uuid slot_id PK
        uuid section_id FK
        date slot_date
        time start_time
        time end_time
        int max_capacity
        int booked_count
    }

    TICKETS {
        uuid ticket_id PK
        varchar ticket_code UK "e.g., IMM-014, IDC-009"
        uuid user_id FK
        uuid section_id FK
        uuid assigned_staff_id FK
        uuid slot_id FK "Nullable for online-only chat"
        varchar channel "online_chat | physical_visit"
        varchar status "waiting | in_service | escalated | completed | cancelled | no_show"
        varchar qr_token UK
        text escalation_reason
        timestamptz created_at
        timestamptz called_at
        timestamptz service_started_at
        timestamptz completed_at
    }

    CHAT_MESSAGES {
        uuid message_id PK
        uuid ticket_id FK
        uuid sender_id FK
        varchar sender_role "bot | student | staff"
        text message_text
        varchar attachment_url
        timestamptz sent_at
    }

    DOCUMENTS {
        uuid document_id PK
        uuid user_id FK
        uuid ticket_id FK
        varchar doc_type "passport | visa_cas | fee_receipt | evisa_share_code"
        varchar file_path
        varchar verification_status "pending | verified | rejected"
        timestamptz uploaded_at
    }

    AUDIT_LOG {
        uuid log_id PK
        uuid actor_id FK
        uuid ticket_id FK
        varchar action
        jsonb metadata
        timestamptz created_at
    }
```

---

### Physical Data Model (PostgreSQL Schema)

```sql
-- Enrolment Stage Enum
CREATE TYPE enrolment_stage_enum AS ENUM (
    'IMMIGRATION_FIRST',
    'FEE',
    'ADMISSION',
    'CARD_COLLECTION',
    'IMMIGRATION_LAST'
);

-- Ticket Channel & Status Enums
CREATE TYPE ticket_channel_enum AS ENUM ('online_chat', 'physical_visit');
CREATE TYPE ticket_status_enum AS ENUM (
    'waiting',
    'in_service',
    'escalated',
    'completed',
    'cancelled',
    'no_show'
);

-- Users Table (Supports OTP Applicants without Student ID & Authenticated Students/Staff)
CREATE TABLE users (
    user_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    student_id VARCHAR(20) UNIQUE, -- Nullable until Admission stage completes
    applicant_ref VARCHAR(30) UNIQUE,
    full_name VARCHAR(120) NOT NULL,
    email VARCHAR(150) UNIQUE,
    phone VARCHAR(30) UNIQUE,
    role VARCHAR(20) NOT NULL CHECK (role IN ('applicant', 'student', 'staff', 'admin')),
    assigned_section_code VARCHAR(10),
    is_available BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 5-Stage Enrolment Tracker per Student
CREATE TABLE enrolment_stages (
    stage_progress_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    stage_name enrolment_stage_enum NOT NULL,
    stage_order INT NOT NULL CHECK (stage_order BETWEEN 1 AND 5),
    status VARCHAR(20) NOT NULL CHECK (status IN ('locked', 'active', 'scheduled', 'completed')),
    completed_at TIMESTAMPTZ,
    UNIQUE (user_id, stage_name)
);

-- Department Sections & Cold-Start Service Baselines
CREATE TABLE sections (
    section_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code VARCHAR(10) UNIQUE NOT NULL, -- IMM, FIN, ADM, IDC
    name VARCHAR(80) NOT NULL,
    default_service_sec INT NOT NULL DEFAULT 420
);

-- Fixed 15-Minute Appointment Slots for Card Collection & Physical Escalations
CREATE TABLE slots (
    slot_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    section_id UUID NOT NULL REFERENCES sections(section_id),
    slot_date DATE NOT NULL,
    start_time TIME NOT NULL,
    end_time TIME NOT NULL,
    max_capacity INT NOT NULL DEFAULT 4,
    booked_count INT NOT NULL DEFAULT 0,
    CHECK (booked_count <= max_capacity)
);

-- Tickets Table (With 4 Lifecycle Timestamps for M/M/c Calibration)
CREATE TABLE tickets (
    ticket_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    ticket_code VARCHAR(20) UNIQUE NOT NULL,
    user_id UUID NOT NULL REFERENCES users(user_id),
    section_id UUID NOT NULL REFERENCES sections(section_id),
    assigned_staff_id UUID REFERENCES users(user_id),
    slot_id UUID REFERENCES slots(slot_id),
    channel ticket_channel_enum NOT NULL DEFAULT 'online_chat',
    status ticket_status_enum NOT NULL DEFAULT 'waiting',
    qr_token VARCHAR(64) UNIQUE,
    escalation_reason TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    called_at TIMESTAMPTZ,
    service_started_at TIMESTAMPTZ,
    completed_at TIMESTAMPTZ
);

-- Enforce Single Active Ticket per User at Database Level
CREATE UNIQUE INDEX idx_one_active_ticket_per_user
ON tickets (user_id)
WHERE status IN ('waiting', 'in_service', 'escalated');

-- Live Chat Messages
CREATE TABLE chat_messages (
    message_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    ticket_id UUID NOT NULL REFERENCES tickets(ticket_id) ON DELETE CASCADE,
    sender_id UUID REFERENCES users(user_id),
    sender_role VARCHAR(15) NOT NULL CHECK (sender_role IN ('bot', 'student', 'staff')),
    message_text TEXT NOT NULL,
    attachment_url TEXT,
    sent_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Uploaded Verification Documents
CREATE TABLE documents (
    document_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    ticket_id UUID REFERENCES tickets(ticket_id) ON DELETE SET NULL,
    doc_type VARCHAR(40) NOT NULL,
    file_path TEXT NOT NULL,
    verification_status VARCHAR(20) NOT NULL DEFAULT 'pending',
    uploaded_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

---

### Class Diagram

```mermaid
classDiagram
    class User {
        +UUID userId
        +String studentId
        +String applicantRef
        +String fullName
        +String email
        +String phone
        +UserRole role
        +Boolean isAvailable
        +requestOTP() void
        +verifyOTP(code) SessionToken
        +assignStudentId(newId) void
    }

    class EnrolmentStage {
        +UUID stageProgressId
        +StageName stageName
        +Int stageOrder
        +StageStatus status
        +DateTime completedAt
        +unlock() void
        +markCompleted() void
    }

    class Ticket {
        +UUID ticketId
        +String ticketCode
        +TicketChannel channel
        +TicketStatus status
        +String qrToken
        +DateTime createdAt
        +DateTime calledAt
        +DateTime serviceStartedAt
        +DateTime completedAt
        +startService(staffId) void
        +escalateToPhysicalSlot(slotId, reason) void
        +completeTicket() void
        +cancelTicket() void
    }

    class AppointmentSlot {
        +UUID slotId
        +Date slotDate
        +Time startTime
        +Time endTime
        +Int maxCapacity
        +Int bookedCount
        +hasAvailability() Boolean
        +reserveSlot() void
    }

    class QueuePredictor {
        +Float defaultServiceSec
        +Float alphaWeight
        +calculateEffectiveServiceTime(recentTickets) Float
        +calculateErlangC(lambda, mu, activeAgents) Float
        +estimateWaitMinutes(position, activeAgents) Int
    }

    class ChatMessage {
        +UUID messageId
        +String senderRole
        +String messageText
        +String attachmentUrl
        +DateTime sentAt
    }

    User "1" --> "5" EnrolmentStage : progresses through
    User "1" --> "0..*" Ticket : creates
    Ticket "1" --> "0..*" ChatMessage : logs
    Ticket "0..*" --> "0..1" AppointmentSlot : scheduled in
    QueuePredictor ..> Ticket : calibrates from
```

---

## 5. Colour Scheme, Typography & Wireframes

### Brand Palette & Accessible Typography
* **Primary Navy (`#0F172A`):** Header bars, primary navigation, and high-contrast text (WCAG AAA compliant).
* **University Emerald (`#059669`):** Completed enrolment stages, verified documents, and active availability badges.
* **Royal Blue (`#2563EB`):** Primary action buttons (*Start Triage*, *Join Live Chat*, *Book ID Slot*).
* **Amber Alert (`#D97706`):** Escalated physical verification notices and prerequisite stage locks.
* **Neutral Surface (`#F8FAFC` / `#FFFFFF`):** Clean card backgrounds minimizing visual clutter on mobile screens.
* **Typography:** **Inter / DM Sans** for crisp UI legibility and tabular numerals (`tabular-nums`) for live $M/M/c$ countdown timers and ticket codes.

---

### Screen-by-Screen Wireframes (All 7 Web Pages)

#### Wireframe 1: Entry & OTP / SSO Authentication Page (`/login`)
```text
+-----------------------------------------------------------------------+
|  [Roehampton Logo]  Virtual Enrolment & Triage Portal                 |
+-----------------------------------------------------------------------+
|                                                                       |
|                Welcome to University Enrolment                        |
|        Complete your enrolment remotely — visit campus only           |
|              when your ID card or physical check is ready.            |
|                                                                       |
|   +-------------------------------+-------------------------------+   |
|   | [New Applicant (No ID Yet)]   |   Returning Student (SSO)     |   |
|   +-------------------------------+-------------------------------+   |
|   |  Email Address or Mobile Number                               |   |
|   |  [ aarav.sharma@email.com                                 ]   |   |
|   |                                                               |   |
|   |  Application Reference (Optional)                             |   |
|   |  [ APP-2026-88412                                         ]   |   |
|   |                                                               |   |
|   |  [ Send 6-Digit Verification OTP ]                            |   |
|   |                                                               |   |
|   |  Enter OTP:  [ 4 ] [ 8 ] [ 2 ] [ 9 ] [ 1 ] [ 0 ]              |   |
|   |  [ Verify & Enter Enrolment Hub ]                             |   |
|   +---------------------------------------------------------------+   |
|   Note: One active enrolment ticket is permitted per user at a time.  |
+-----------------------------------------------------------------------+
```

#### Wireframe 2: 5-Stage Enrolment Pipeline Hub (`/enrolment`)
```text
+-----------------------------------------------------------------------+
|  Roehampton Enrolment   |  Applicant: Aarav Sharma (ID: Pending)      |
+-----------------------------------------------------------------------+
|  YOUR 5-STEP ENROLMENT PROGRESS                                       |
|                                                                       |
|  [1. Immigration First]  -->  [2. Fee]  -->  [3. Admission]           |
|     (ACTION NEEDED)           (Locked)         (Locked)               |
|                                                                       |
|  -->  [4. Card Collection]  -->  [5. Immigration Last Submission]     |
|            (Locked)                        (Locked)                   |
+-----------------------------------------------------------------------+
|  CURRENT STEP: 1. IMMIGRATION FIRST PROCESS                           |
|  Status: Ready for Online Triage & Document Check                     |
|  Live Chat Wait Estimate (M/M/c): ~4 mins (3 Officers Online)         |
|                                                                       |
|  [ Start Guided Triage & Upload Documents -> ]                        |
+-----------------------------------------------------------------------+
```

#### Wireframe 3: Guided Triage Bot & Document Upload Screen (`/triage/immigration-first`)
```text
+-----------------------------------------------------------------------+
|  <- Back to 5-Step Hub   |   Stage 1: Immigration First Triage Bot    |
+-----------------------------------------------------------------------+
|  [Bot]: Hello Aarav! Before connecting you to an Immigration Officer, |
|         let's check your documents to save you time.                  |
|                                                                       |
|  [Bot]: Do you have your Passport, CAS Letter, and Visa/Entry ready?  |
|         [ Yes, all documents ready ]   [ I have a question first ]    |
|                                                                       |
|  REQUIRED DOCUMENT UPLOADS:                                           |
|  1. Passport Photo Page (PDF/JPG)      [✓ passport_aarav.pdf]         |
|  2. CAS Statement / Visa Vignette      [ + Click to Upload File ]     |
|                                                                       |
|  [ Submit Documents & Connect to Live Staff Chat ]                    |
+-----------------------------------------------------------------------+
```

#### Wireframe 4: Live Staff Chat & $M/M/c$ Wait Tracker (`/chat/IMM-014`)
```text
+-----------------------------------------------------------------------+
|  Ticket: IMM-014 (Immigration First)        |   [ Cancel / Leave ]    |
+-----------------------------------------------------------------------+
|  QUEUE STATUS: Position #2 in Chat Queue   |   Est. Wait: ~3 mins     |
|  (Calculated via M/M/c Erlang C across 3 active Immigration staff)    |
+-----------------------------------------------------------------------+
|  [10:04] Bot: Documents received (passport_aarav.pdf, cas.pdf).       |
|  [10:06] Officer Sarah joined the chat.                               |
|  [10:07] Sarah: Hi Aarav, I have verified your CAS and passport scan. |
|          Your Immigration First stage is now APPROVED!                |
|  [10:07] System: Stage 1 Completed. Stage 2 (Fee) is now UNLOCKED.    |
|                                                                       |
|  [ Proceed to Stage 2: Fee Verification -> ]                          |
+-----------------------------------------------------------------------+
|  [ Type a message or attach document...                  ] [ Send ]   |
+-----------------------------------------------------------------------+
```

#### Wireframe 5: Fixed Physical Appointment & Offline QR Pass (`/pass/IDC-009`)
```text
+-----------------------------------------------------------------------+
|  <- Back to 5-Step Hub   |   Campus Appointment & QR Pass             |
+-----------------------------------------------------------------------+
|  STAGE 4: PHYSICAL ID CARD COLLECTION (CONFIRMED)                     |
|  Student Name: Aarav Sharma       |   Student ID: ROE-2609412         |
|  Ticket Code:  IDC-009            |   Desk: Registry Hall - Desk 2    |
|  Fixed Window: Thursday, 17 Sept  |   10:15 AM – 10:30 AM             |
|                                                                       |
|                     +-----------------------+                         |
|                     |  [  QR CODE IMAGE  ]  |                         |
|                     |  [  SCAN AT DESK   ]  |                         |
|                     +-----------------------+                         |
|                        Backup PIN: 8492                               |
|                                                                       |
|  [ Download Pass for Offline Use ]     [ Reschedule Time Slot ]       |
|  *Please arrive no earlier than 5 minutes before your fixed slot.     |
+-----------------------------------------------------------------------+
```

#### Wireframe 6: Staff Triage, Chat & Escalation Workspace (`/staff/workspace`)
```text
+-----------------------------------------------------------------------+
|  Staff Workspace (Section: Immigration)   |   Status: [● Available v] |
+-----------------------------------------------------------------------+
|  WAITING CHATS (4)       |  ACTIVE CHAT: IMM-014 (Aarav Sharma)       |
|  > IMM-014 (Wait: 2m)    |  Applicant Ref: APP-2026-88412             |
|    IMM-015 (Wait: 5m)    |  Uploaded Docs: [passport.pdf] [cas.pdf]   |
|    IMM-016 (Wait: 8m)    |  ----------------------------------------  |
|                          |  [Chat Transcript & Reply Box...]          |
|  SCHEDULED SLOTS TODAY   |                                            |
|  10:15 - IMM-003 (QR)    |  STAFF RESOLUTION ACTIONS:                 |
|  10:30 - IMM-004 (QR)    |  [✓ Approve Stage & Advance Student]       |
|                          |  [↗ Escalate to Fixed Physical Slot]       |
|                          |  [⇄ Transfer Section]   [✕ Mark No-Show]   |
+-----------------------------------------------------------------------+
```

#### Wireframe 7: Campus Check-In Scanner & Scheduled Slot Board (`/campus/display`)
```text
+-----------------------------------------------------------------------+
|  UNIVERSITY OF ROEHAMPTON — ENROLMENT & ID DESK CHECK-IN              |
+-----------------------------------------------------------------------+
|  DESK QR SCANNER / PIN LOOKUP        |  CURRENT APPOINTMENT WINDOW    |
|  [ Scan Student QR or Enter PIN ]    |  Slot: 10:15 AM – 10:30 AM     |
|  [ Verify & Start Service Timer ]    |  ----------------------------  |
|                                      |  IDC-009  -->  ID Desk 2       |
|  Last Scanned: IDC-008 (Completed)   |  IDC-010  -->  ID Desk 3       |
|  Service Duration Logged: 3m 42s     |  IMM-003  -->  Escalation 1    |
+-----------------------------------------------------------------------+
```

---

## 6. Governance, Ethical Considerations & Project Management

### Development Code of Conduct
* **Version Control Discipline:** All features are developed on isolated Git branches (`feat/otp-auth`, `feat/mmc-predictor`, `feat/socket-chat`) and merged via tested pull requests to maintain a clean main branch.
* **Supervisor Alignment:** Major architectural or scope adjustments are reviewed and confirmed with Dr. Sameena Naaz prior to implementation.
* **Reproducibility:** All environment variables, database migrations, and seed scripts are documented in the repository `README.md`.

### Legal, Ethical & Professional Standards
1. **UK GDPR & Document Data Minimization:**
   * Uploaded identity files (passports, visas, CAS letters) and temporary OTP applicant sessions are encrypted in transit (HTTPS/WSS) and at rest.
   * Automated retention policies purge sensitive verification uploads and guest tokens once enrolment and compliance checks conclude.
2. **Digital Inclusion & WCAG 2.1 AA Accessibility:**
   * Mobile-first PWA layout supports screen readers, high-contrast status badges, and downloadable offline QR passes so international students without immediate UK mobile data are never excluded.
3. **Fairness & Anti-Hoarding Controls:**
   * Enforcing a single active ticket per verified user and OTP rate limiting prevents queue spamming and ensures equitable access to staff support.
4. **Use of AI Disclosure:**
   * Generative AI tools were used to assist with literature structuring, diagram syntax generation, and code debugging; all system architecture decisions, queueing theory derivations ($M/M/c$ and Cold-Start blending), database schemas, and empirical evaluations were independently designed, implemented, and validated by the author.

### Supervisor Meeting Summary & Milestone Log
* **Milestone 1 (Initial Architecture & $M/M/c$ Engine):** Defined multi-section queueing (`ENR`, `FIN`, `IDC`), OTP guest entry for applicants without a Student ID, and the Cold-Start service-time estimator.
* **Milestone 2 (Supervisor Review with Dr. Sameena Naaz):** Pivoted to a **Remote-First Chat Triage & Virtual Enrolment System**, incorporating a lightweight rule-based pre-chat bot and **fixed 15-minute physical appointment slots** for ID card collection and escalated document checks.
* **Milestone 3 (5-Stage Pipeline & Full Specification):** Mapped the ordered university enrolment pipeline (*Immigration First Process $\rightarrow$ Fee $\rightarrow$ Admission $\rightarrow$ Card Collection $\rightarrow$ Immigration Last Submission*) into the full-stack schema, wireframes, and SimPy evaluation plan.
