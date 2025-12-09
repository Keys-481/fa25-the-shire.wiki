## Components Overview
Shared React components used across the app.

## Admin User Management (`components/AdminUserComponents`)
`AddUser.jsx`
* Form to create a new user
* Captures name, email, phone, password, roles, and default view.
* Shows a live permission preview based on selected roles.

`EditUser.jsx`
* Edits an existing user.
* Updates basic info, roles, default view, advising relationships, and student programs.
* Uses diffs to figure out which programs/advising links to add/remove on save.

`RoleList.jsx`
* Groups users by role and lists them in collapsible sections.
* Lets admins pick a user to edit or start the “add user” flow.

## Comment Components (`components/CommentComps`)
`CommentsContainer.jsx`
* Fetches and displays all comments for a given student/program.
* Hosts the list of comments and the comment form.

`CommentItem.jsx`
* Renders a single comment (author, timestamp, text).

`CommentForm.jsx`
* Form for adding or editing a comment.
* Handles text input and submit/cancel actions.

## Degree Plan Components (`components/DegreePlanComponents`)
`DegreePlan.jsx`
* Main container for a student’s degree plan.
* Switches between semester view and requirement view.
* Coordinates plan updates, course status changes, and data loading.

`SemesterView.jsx`
* Shows courses grouped by semester.
* Highlights course status (Planned, In Progress, Completed, etc.).

`RequirementView.jsx`
* Shows the plan organized by requirement groups (core, electives, certificates).
* Uses row-level subcomponents from `reqViewComps`.

`GradStatus.jsx`
* Displays the student’s graduation application status.
* Provides controls to apply for graduation when allowed.

### Requirement View Subcomponents (`DegreePlanComponents/reqViewComps`)
`ReqRow.jsx`
* Header row for a requirement group (e.g., “Core Courses”, “Electives”).

`CourseRow.jsx`
* Read-only display of a course within a requirement.

`CourseEditRow.jsx`
* Editable row for changing course status/semester within a requirement.

`CertificateAlert.jsx`
* Visual indicator when a course overlaps with certificate requirements.

### Degree Plan Utilities (`DegreePlanComponents/utils`)
`requirementsHelpers.js`
* Helper functions to transform requirement/plan data for RequirementView and related components.

## Selectors & Search
`CourseSelector.jsx`
* Reusable course selection component (dropdown or search).
* Used in admin/course-related flows and degree plan editing.

`ProgramSelector.jsx`
* Reusable program selection component.
* Used when switching between or assigning programs.

`SearchBar.jsx`
* Generic search input with optional label/button.
* Used in list/search pages (students, users, courses, etc.).

## Layout & Shared UI
`GradLayout.jsx`
* Layout wrapper for graduation-related pages.
* Provides consistent structure and headings.

`ReportLayout.jsx`
* Layout wrapper for reporting/analytics pages.

`Logo.jsx`
* Renders the app logo used on login and navbars.

`LogoutButton.jsx`
* Triggers logout and redirects to login.

`NotifButton.jsx`
* Button to open the Notifications page.
* Often shows an icon or unread indicator.

`TimeoutPopup.jsx`
* Modal shown when the session is about to time out or user is idle.

## Navigation Bars (`components/NavBars`)
`AdminNavBar.jsx`
* Navigation for admin pages (Users, Courses, Reports, Settings).

`AdvisorNavBar.jsx`
* Navigation for advisor pages (Dashboard, Advising, Reports, Settings).

`StudentNavBar.jsx`
* Navigation for student pages (Dashboard, Degree Tracking, Settings).

`AccountingNavBar.jsx`
* Navigation for accounting pages (Dashboard, Graduation Report, Reports, Settings).