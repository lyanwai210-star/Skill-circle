# Database Design: SkillCircle

## 1. Overview
The database for **SkillCircle** supports user accounts, teach/learn skill listings, peer learning session requests, and post-session ratings and feedback. It can be implemented in a relational database such as PostgreSQL, MySQL, or SQLite.

## 2. Entity-Relationship Summary
- A **User** can have many **UserSkills** (each linked to a **Skill** with a `type` of `TEACH` or `LEARN`).
- A **User** can send many **SessionRequests** (`requester_id`) and receive many **SessionRequests** (`provider_id`) for a **Skill**.
- A completed **SessionRequest** can have **Feedback** submitted by a `reviewer_id` about a `reviewee_id`.

## 3. Tables & Schema

### 3.1 `users`
Stores student account and profile information.
| Column | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `UUID / INT` | `PRIMARY KEY` | Unique user identifier |
| `full_name` | `VARCHAR(120)` | `NOT NULL` | Student's full name |
| `email` | `VARCHAR(180)` | `NOT NULL, UNIQUE` | Student's login/contact email |
| `password_hash` | `VARCHAR(255)` | `NOT NULL` | Hashed password |
| `university` | `VARCHAR(150)` | `NULL` | University or faculty name |
| `bio` | `TEXT` | `NULL` | Short introduction and learning goals |
| `preferred_mode` | `VARCHAR(20)` | `DEFAULT 'BOTH'` | `ONLINE`, `CAMPUS`, or `BOTH` |
| `created_at` | `TIMESTAMP` | `DEFAULT CURRENT_TIMESTAMP` | Account creation timestamp |

### 3.2 `skills`
Stores standardized or cataloged skills.
| Column | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `UUID / INT` | `PRIMARY KEY` | Unique skill identifier |
| `name` | `VARCHAR(100)` | `NOT NULL, UNIQUE` | Skill name (e.g., Coding, UI Design, English) |
| `category` | `VARCHAR(80)` | `NULL` | Skill category (e.g., Tech, Design, Language) |

### 3.3 `user_skills`
Join table connecting users to skills they can **teach** or want to **learn**.
| Column | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `UUID / INT` | `PRIMARY KEY` | Unique record identifier |
| `user_id` | `UUID / INT` | `NOT NULL, FK -> users(id)` | Owner of the skill listing |
| `skill_id` | `UUID / INT` | `NOT NULL, FK -> skills(id)` | Referenced skill |
| `role_type` | `VARCHAR(10)` | `NOT NULL` | `TEACH` or `LEARN` |
| `proficiency_note` | `VARCHAR(255)` | `NULL` | Optional level or short note |
| `created_at` | `TIMESTAMP` | `DEFAULT CURRENT_TIMESTAMP` | Creation timestamp |

> **Unique Constraint:** `(user_id, skill_id, role_type)` to prevent duplicate entries of the same skill and role for one user.

### 3.4 `session_requests`
Stores peer-learning session requests and their lifecycle status.
| Column | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `UUID / INT` | `PRIMARY KEY` | Unique session identifier |
| `requester_id` | `UUID / INT` | `NOT NULL, FK -> users(id)` | Student requesting the learning session |
| `provider_id` | `UUID / INT` | `NOT NULL, FK -> users(id)` | Student offering to teach the skill |
| `skill_id` | `UUID / INT` | `NOT NULL, FK -> skills(id)` | Skill to be taught/exchanged |
| `session_mode` | `VARCHAR(20)` | `NOT NULL` | `ONLINE` or `CAMPUS` |
| `scheduled_at` | `TIMESTAMP` | `NOT NULL` | Proposed or agreed session time |
| `message` | `TEXT` | `NULL` | Optional request details or location/link note |
| `status` | `VARCHAR(20)` | `DEFAULT 'PENDING'` | `PENDING`, `ACCEPTED`, `DECLINED`, `COMPLETED`, `CANCELLED` |
| `created_at` | `TIMESTAMP` | `DEFAULT CURRENT_TIMESTAMP` | Request creation timestamp |

### 3.5 `feedback`
Stores ratings and written reviews after a session is completed.
| Column | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `UUID / INT` | `PRIMARY KEY` | Unique feedback identifier |
| `session_id` | `UUID / INT` | `NOT NULL, FK -> session_requests(id)` | Completed session being reviewed |
| `reviewer_id` | `UUID / INT` | `NOT NULL, FK -> users(id)` | User leaving the rating/review |
| `reviewee_id` | `UUID / INT` | `NOT NULL, FK -> users(id)` | User receiving the rating/review |
| `rating` | `INT` | `NOT NULL, CHECK (rating BETWEEN 1 AND 5)` | Star rating from 1 to 5 |
| `comment` | `TEXT` | `NULL` | Written feedback after the session |
| `created_at` | `TIMESTAMP` | `DEFAULT CURRENT_TIMESTAMP` | Submission timestamp |

> **Unique Constraint:** `(session_id, reviewer_id)` so each participant submits at most one review per session.

## 4. Recommended Indexes
- `idx_user_skills_skill_role` on `user_skills(skill_id, role_type)` for fast skill matching and search.
- `idx_session_requests_provider_status` on `session_requests(provider_id, status)` for loading incoming session requests.
- `idx_feedback_reviewee` on `feedback(reviewee_id)` for calculating average ratings and displaying profile reviews.