# Acceptance Criteria: SkillCircle

This document defines testable acceptance criteria for the core features of **SkillCircle** using **Given / When / Then** scenarios.

## 1. User Registration & Authentication

### AC-01.1: Successful Student Registration
- **Given** a visitor is on the registration page with valid name, email, and password
- **When** the visitor submits the registration form
- **Then** a new student account is created, the user is logged in, and they are redirected to their profile or skill setup page.

### AC-01.2: Duplicate Email Rejection
- **Given** an account with `student@university.edu` already exists
- **When** a user attempts to register with `student@university.edu`
- **Then** registration is rejected and a clear error message informs the user that the email is already in use.

### AC-01.3: User Login
- **Given** a registered student has a valid email and password
- **When** they submit the login form
- **Then** they are authenticated and taken to the main dashboard/browse view.

## 2. Skill Profiles (Teach & Learn)

### AC-02.1: Adding Skills to Teach and Learn
- **Given** a logged-in student is on their skill profile page
- **When** they add a skill to teach (e.g., "Python") and a skill to learn (e.g., "UI Design") and save
- **Then** both skills appear on their profile and are saved in the database.

### AC-02.2: Removing a Skill
- **Given** a student has an existing skill listed on their profile
- **When** they click remove/delete on that skill
- **Then** the skill is removed from their profile and no longer appears in matching results for that skill.

## 3. Skill Matching & Discovery

### AC-03.1: Suggested Skill Matches
- **Given** Student A wants to learn "Photography" and Student B teaches "Photography"
- **When** Student A views skill matches or searches for "Photography"
- **Then** Student B appears in the matching/search results along with their listed skills and availability.

### AC-03.2: Empty Search / No Match State
- **Given** a student searches for a skill that no current user offers
- **When** the search executes
- **Then** a friendly message is displayed indicating no matching peers were found, with an option to clear filters.

## 4. Session Requests

### AC-04.1: Sending a Session Request
- **Given** Student A is viewing Student B's profile
- **When** Student A submits a session request with a skill, preferred time, and online/campus format
- **Then** a session request is saved with status `PENDING` and appears in both students' session lists.

### AC-04.2: Accepting or Declining a Session Request
- **Given** Student B has a `PENDING` session request from Student A
- **When** Student B clicks **Accept** (or **Decline**)
- **Then** the session status updates to `ACCEPTED` (or `DECLINED`) and is visible to both users.

### AC-04.3: Completing a Session
- **Given** a session has status `ACCEPTED`
- **When** a participant marks the session as `COMPLETED`
- **Then** the session status updates to `COMPLETED` and the feedback option becomes available.

## 5. Ratings and Feedback

### AC-05.1: Submitting Ratings and Feedback
- **Given** a session between Student A and Student B is `COMPLETED`
- **When** Student A submits a rating (1–5) and a text review for Student B
- **Then** the feedback is saved, Student B's average rating updates, and the review appears on Student B's profile.

### AC-05.2: Preventing Duplicate Feedback for Same Session
- **Given** Student A has already submitted feedback for a specific completed session
- **When** Student A revisits that session
- **Then** they cannot submit duplicate feedback for the same session.