This document provides an overview of the application's database structure, including tables, columns, relationships and data types, and constraints.

---

## Custom Enums

### `grade`
* A+
* A
* A-
* B+
* B
* B-
* C+
* C
* C-
* D+
* D
* D-
* F
* W

### `program_type`
* masters
* certificate
* undergraduate

### `requirement_type`
* core
* elective
* culminating_activity
* portfolio
* thesis
* research
* misc

### `cert_status`
* in_progress
* completed

### `role_name`
* admin
* advisor
* student
* accounting

### `semester_type`
* FA
* SP
* SU

### `course_status`
* Unplanned
* Planned
* In Progress
* Completed
* Dropped
* Failed
* Withdrawn

### `permission_name`
* view_all_students
* view_assigned_students
* view_own_data
* edit_degree_plan
* comment_create
* comment_edit
* comment_delete
* enrollment_reporting
* graduation_reporting
* user_create
* user_modify
* user_delete
* user_grant_permissions
* course_create
* course_modify
* course_delete

### `grad_status`
* Not Applied
* Applied
* Under Review
* Approved
* Rejected

## Core User and Access Management

### `users`
| Column | Type | Notes |
|--------|------|-------|
| user_id | integer | Primary Key, auto-increment |
| password_hash | varchar(255) | NOT NULL, hashed password |
| email | varchar(255) | NOT NULL, UNIQUE |
| phone_number | varchar(20) | UNIQUE|
| first_name | varchar(50) | NOT NULL |
| last_name | varchar(50) | NOT NULL |
| public_id | varchar(9) | UNIQUE NOT NULL |
| default_view | integer | references roles (role_id) |

### `roles`
| Column | Type | Notes |
|--------|------|-------|
| role_id | integer | Primary Key, auto-increment |
| role_name | enum | `role_name` enum, NOT NULL, UNIQUE |

### `permissions`
| Column | Type | Notes |
|--------|------|-------|
| permission_id | integer | Primary Key, auto-increment |
| permission_name | enum | `permission_name` enum, NOT NULL, UNIQUE |

### `role_permissions`
| Column | Type | Notes |
|--------|------|-------|
| role_id | integer | FK → `roles.role_id`, NOT NULL |
| permission_id | integer | FK → `permissions.permission_id`, NOT NULL |
- **Primary Key**: `(role_id, permission_id)`  
- Linking table for many-to-many relationship between roles and permissions.

### `user_roles`
| Column | Type | Notes |
|--------|------|-------|
| user_id | integer | FK → `users.user_id`, NOT NULL |
| role_id | integer | FK → `roles.role_id`, NOT NULL |
- **Primary Key**: `(user_id, role_id)`  
- Allows users to have multiple roles simultaneously.

### `user_permissions` *(optional overrides)*
| Column | Type | Notes |
|--------|------|-------|
| user_id | integer | FK → `users.user_id`, NOT NULL |
| permission_id | integer | FK → `permissions.permission_id`, NOT NULL |
| grant_or_revoke | boolean | `true` = grant extra, `false` = revoke, NOT NULL |
- **Primary Key**: `(user_id, permission_id)`  
- Allows per-user permission overrides beyond roles.

### `user_settings`
| Column | Type | Notes |
|--------|------|-------|
| user_id | integer | FK → `users.user_id`, NOT NULL |
| theme | varchar(20) | NOT NULL, default `light` |
| font_size_change | varchar(10) | NOT NULL, default `0px` |
| font_family | varchar(100) | NOT NULL, default `Arial, sans-serif` |

---

## Students and Advisors

### `students`
| Column | Type | Notes |
|--------|------|-------|
| student_id | integer | Primary Key, auto-increment |
| school_student_id | varchar(9) | Official student ID, FK → `users.public_id`, UNIQUE |
| user_id | integer | Unique, FK → `users.user_id`, NOT NULL |

### `advisors`
| Column | Type | Notes |
|--------|------|-------|
| advisor_id | integer | Primary Key, auto-increment |
| user_id | integer | Unique, FK → `users.user_id`, NOT NULL |

### `advising_relations`
| Column | Type | Notes |
|--------|------|-------|
| advisor_id | integer | FK → `advisors.advisor_id`, NOT NULL |
| student_id | integer | FK → `students.student_id`, NOT NULL |
- **Primary Key**: `(advisor_id, student_id)`

---

## Programs and Courses

### `programs`
| Column | Type | Notes |
|--------|------|-------|
| program_id | integer | Primary Key, auto-increment |
| program_name | varchar(255) | NOT NULL |
| program_type | enum | `program_type` enum, NOT NULL |

### `courses`
| Column | Type | Notes |
|--------|------|-------|
| course_id | integer | Primary Key, auto-increment |
| course_code | varchar(20) | NOT NULL |
| course_name | varchar(255) | NOT NULL |
| credits | integer | NOT NULL |

### `semesters`
| Column | Type | Notes |
|--------|------|-------|
| semester_id | integer | Primary Key, auto-increment |
| semester_name | varchar(50) | NOT NULL, e.g., `Fall 2025` |
| semester_type | enum | 'FA', 'SP', 'SU' |
| sem_start_date | date | NOT NULL |
| sem_end_date | date | NOT NULL |

### `certificates`
| Column | Type | Notes |
|--------|------|-------|
| certificate_id | integer | Primary Key, auto-increment |
| certificate_name | varchar(255) | NOT NULL |
| certificate_short_name | varchar(50) | UNIQUE NOT NULL |
| program_id | integer | FK → programs.program_id |

---

## Program Requirements

### `program_requirements`
| Column | Type | Notes |
|--------|------|-------|
| requirement_id | integer | Primary Key, auto-increment |
| program_id | integer | FK → `programs.program_id`, NOT NULL |
| requirement_type | enum | `requirement_type` enum, NOT NULL |
| req_description | text | NOT NULL |
| required_credits | integer | NOT NULL |
| parent_requirement_id | integer | FK → `program_requirements.requirement_id` |
| display_order | integer | NOT NULL, default `0` |

### `requirement_courses`
| Column | Type | Notes |
|--------|------|-------|
| requirement_id | integer | FK → `program_requirements.requirement_id`, NOT NULL |
| course_id | varchar(20) | FK → `courses.course_id`, NOT NULL |
- **Primary Key**: `(requirement_id, course_id)`

---

## Student Plans & Enrollments

### `degree_plans`
| Column | Type | Notes |
|--------|------|-------|
| plan_id | integer | Primary Key, auto-increment |
| program_id | integer | FK → `programs.program_id`, NOT NULL |
| student_id | integer | FK → `students.student_id`, NOT NULL |
| course_id | integer | FK → `courses.course_id`, NOT NULL |
| semester_id | integer | FK → `semesters.semester_id`, NOT NULL |
| catalog_year | varchar(9) | NOT NULL |
| course_status | enum | `course_status` enum |

### `enrollments`
| Column | Type | Notes |
|--------|------|-------|
| enrollment_id | integer | Primary Key, auto-increment |
| student_id | integer | FK → `students.student_id`, NOT NULL |
| course_id | integer | FK → `courses.course_id`, NOT NULL |
| semester_id | integer | FK → `semesters.semester_id`, NOT NULL |
| grade | enum | `grade` enum |

### `degree_plan_comments`
| Column | Type | Notes |
|--------|------|-------|
| comment_id | integer | Primary Key, auto-increment |
| plan_id | integer | FK → `degree_plans.plan_id`, NOT NULL |
| author_id | integer | FK → `users.user_id`, NOT NULL (author) |
| comment_text | text | NOT NULL |
| created_at | timestamp | NOT NULL, default current_timestamp |
| updated_at | timestamp | NOT NULL, default current_timestamp |

### `student_programs`
| Column | Type | Notes |
| student_id | integer | FK → `students.student_id` |
| program_id | integer | FK → `program.program_id` |
- **Primary Key**: `(student_id, program_id)`

---

## Notifications

### `comment_notifications`
| Column | Type | Notes |
|--------|------|-------|
| notification_id | integer | Primary Key, auto-increment |
| recipient_id | integer | FK → `users.user_id`, NOT NULL |
| triggered_by | integer | FK → `users.user_id`, NOT NULL |
| title | text | title of notification |
| notif_message | text | NOT NULL |
| comment_id | integer | FK → `degree_plan_comments.comment_id`, NOT NULL |
| program_id | integer | FK → `programs.program_id`, NOT NULL |
| student_id | integer | FK → `students.student_id`, NOT NULL |
| school_student_id | varchar(9) | FK → `students.school_student_id`, NOT NULL |
| created_at | timestamp | NOT NULL, default current_timestamp |
| read_at | timestamp | Timestamp of when the user read the notification |

---

## Course Relationships

### `course_prerequisites`
| Column | Type | Notes |
|--------|------|-------|
| course_id | integer| FK → `courses.course_id`, NOT NULL |
| prereq_course_id | integer | FK → `courses.course_id`, NOT NULL |
- **Primary Key**: `(course_id, prereq_course_id)`

### `course_offerings`
| Column | Type | Notes |
|--------|------|-------|
| course_id | varchar(20) | FK → `courses.course_id`, NOT NULL |
| semester_type | enum | `semester_type` enum NOT NULL |
- **Primary Key**: `(course_id, semester_type)`

---

## Certificates

### `certificate_courses`
| Column | Type | Notes |
|--------|------|-------|
| certificate_id | integer | FK → `certificates.certificate_id`, NOT NULL |
| course_id | integer | FK → `courses.course_id`, NOT NULL |
- **Primary Key**: `(certificate_id, course_id)`

### `student_certificates`
| Column | Type | Notes |
|--------|------|-------|
| student_id | integer | FK → `students.student_id`, NOT NULL |
| certificate_id | integer | FK → `certificates.certificate_id`, NOT NULL |
| status | enum | `in_progress`, `completed`, NOT NULL |
- **Primary Key**: `(student_id, certificate_id)`

## Graduates

### `graduation_application`
| Column | Type | Notes |
|--------|------|-------|
| application_id | integer | Primary Key, auto-increment |
| student_id | integer | FK → `students.student_id`, NOT NULL |
| program_id | integer | FK → `programs.program_id` |
| grad_status | enum | `grad_status` enum |
| applied_at | timestamp w/ time zone | application timestamp, NOT NULL |
| status_updated_at | timestamp w/ time zone | application status update timestamp, NOT NULL |