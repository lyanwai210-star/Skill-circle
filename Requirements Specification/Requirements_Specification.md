# Requirements Specification: SkillCircle

## 1. Purpose
This document defines the functional and non-functional requirements for the **SkillCircle** student skill exchange web application MVP.

## 2. User Roles
- **Student User:** A registered university student who can create a profile, list skills to teach and learn, browse/match with other students, send/manage session requests, and leave ratings and feedback.
- **Guest / Unauthenticated Visitor:** A visitor who can view the landing page and public overview of how SkillCircle works before signing up or logging in.

## 3. Functional Requirements

### FR-01: User Account & Profile Management
- **FR-01.1 Registration:** Students can register an account using their name, email, password, and university/academic info.
- **FR-01.2 Login & Logout:** Registered students can log in and log out securely.
- **FR-01.3 Profile Setup:** Students can edit their bio, availability (online / on-campus), and contact/meeting preference.

### FR-02: Skill Listings (Teach & Learn)
- **FR-02.1 Add Skills to Teach:** Students can add one or more skills they can teach (e.g., coding, design, languages, presentation, photography) with a brief proficiency note.
- **FR-02.2 Add Skills to Learn:** Students can add one or more skills they want to learn.
- **FR-02.3 Manage Skills:** Students can edit or remove their listed teach/learn skills.

### FR-03: Skill Discovery & Matching
- **FR-03.1 Browse Students:** Students can view other student profiles and their listed skills.
- **FR-03.2 Search & Filter:** Students can search or filter by skill name or learning mode (online or campus).
- **FR-03.3 Skill Match Suggestions:** The system highlights or suggests students whose **Skills to Teach** match the current user's **Skills to Learn** (and vice versa for mutual exchange).

### FR-04: Session Requests
- **FR-04.1 Create Session Request:** A student can request a short learning session with another student, specifying the target skill, proposed date/time, format (online or campus), and a short message.
- **FR-04.2 Accept / Decline Request:** The recipient student can accept or decline incoming session requests.
- **FR-04.3 View & Update Session Status:** Both students can view upcoming, pending, or completed sessions and mark a session as completed.

### FR-05: Ratings and Feedback
- **FR-05.1 Submit Rating & Review:** After a session is marked completed, participating students can submit a star rating (e.g., 1 to 5) and a short feedback comment.
- **FR-05.2 Display Trust Metrics:** Each student profile displays their average rating and past feedback to help build community trust.

## 4. Non-Functional Requirements
- **NFR-01 Usability:** The interface should be clean, intuitive, and easy for university students to navigate without training.
- **NFR-02 Performance:** Standard page loads and search/filter actions should respond quickly (ideally under 2 seconds under normal load).
- **NFR-03 Responsive Design:** The website should work smoothly on both desktop browsers and mobile screens.
- **NFR-04 Security & Privacy:** Passwords must be hashed before storage, and sensitive account credentials should never be exposed publicly.
- **NFR-05 Maintainability:** Code and database schema should be organized clearly so features can be iterated in short Agile sprints.