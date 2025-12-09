## Auth Routes
Handles authentication requests when logging in

`POST /login`:
* Authenticates a user using an `identifier` and `password`
  * `identifier` can be either an `email` or `phone_number`
* Looks up the user in `users` by `email = identifier` or `phone_number = identifier`
* Selects a `primary_role` for the user from `user_roles` → `roles`
  * `admin` → `advisor` → `accounting` → `student`
  * Default is `student`
* Verifies the provided password against `users.password_hash` using bcrypt
* On success, returns:
  * token: `"dev-token"` (currently a placeholder for development)
  * `user` object with:
    * `id` (user_id)
    * `public_id`
    * `email`
    * `phone_number`
    * `first_name`
    * `last_name`
    * `role`
    * `default_view` (if users have multiple roles)
* Access:
  * Public: does not require prior authentication
* Responses:
  * 200 - login successful, token + user info returned
  * 400 - missing `identifier` or `password`
  * 401 - invalid credentials
  * 500 - internal server error

## Comment Routes
Handles requests related to the comment entity

`POST /comments`:
* Creates a new comment on a student's degree plan for a specific program
* Request body:
  * `programID` - program identifier
  * `studentSchoolId` - student's `school_student_id`
  * `commentText` - text content of comment
* Uses `req.user.user_id` as the author of the comment
* Behavior:
  * Looks up the student by `schoolStudentId`
  * Checks access based on the current user's roles:
    * Admin - can comment on any student
    * Advisor - can comment only on students they advise
    * Student - can comment only on their own degree plan
  * Trims `commentText` and creates comment using `CommentModel`
* Responses:
  * 201 - comment created, returns the created comment object
  * 400 - missing required fields
  * 403 - user is not allowed to comment on degree plan
  * 404 - student not found
  * 500 - internal server error

`GET /comments`:
* Retrieves all comments for a specific student's degree plan in a given program
* Query pararmeters:
  * `programId` - program identifier
  * `studentSchoolId` - student's `school_student_id`
* Uses `req.user.user_id` as the current user for access checks
* Behavior:
  * Looks up the student by `studentSchoolId`
  * Checks access based on the current user's roles:
    * Admin - can view comments for any student
    * Advisor - can view comments only for their assigned students
    * Student - can view comments only for their own degree plan
  * If allowed, returns all comments using the `CommentModel` (program and student)
* Responses:
  * 200 - array of comment objects returned
  * 400 - missing `programId` or `studentSchoolId` parameters
  * 403 - user is not allowed to view comments for that degree plan
  * 404 - student not found
  * 500 - internal server error

`DELETE /comments/:commentId`:
* Delets a single comment by its ID
* Route params:
  * `commentId` - ID of the comment to delete
* Behavior
  * Calls `CommentModel` to delete the comment
  * If a comment is found and deleted, a success message is returned along with the deleted `comment_id`
* Access:
  * Handler doesn't check roles, but the route is protected by authentication middleware
* Responses:
  * 200 - comment deleted successfully
  * 400 - missing `commentId` parameter
  * 404 - comment not found
  * 500 - internal server error

`PUT /comments/:commentId`:
* Updates the text of an existing comment
* Route params:
  * `commentId` - ID of the comment to update
* Request body:
  * `newText` - new comment text
* Behavior:
  * Calls `CommentModel` to edit the comment
  * Returns the edited comment object on success
* Access:
  * Handler doesn't check roles, but the route is protected by authentication middleware
* Responses:
  * 200 - updated comment object returned
  * 400 - missing `commentId` or `newText` parameters
  * 404 - comment not found
  * 500 - internal server error

## Course Routes
Handles requests related to the course entity

`GET /courses/search`:
* Searches for courses by course name `q1`, course code `q2`, or both.
* Returns enriched course data including course offerings and prerequisites.
* Query:
  * `q1` - partial/full course name (optional)
  * `q2` - partial/full course code (optional)
* Responses:
  * 200 - array of matching courses `{id, code, name, credits, offerings, prerequisites}`
  * 400 - neither `q1` or `q2` are provided
  * 404 - no matching courses found
  * 500 - internal server error

`POST /courses`:
* Creates a new course with optional prerequisites and semester offerings
* Body:
  * `name` - course name
  * `code` - course code
  * `credits` - number of credits
  * `prerequisites` - optional CSV course codes
  * `offerings` - optional CSV semester codes
* Responses:
  * 201 - newly created course `{id, name, code, credits}`
  * 500 - internal server error

`PUT /courses/:id`:
* Updates an existing course and its prerequisites/offerings
* Params:
  * `id` - internal course ID
* Body:
  * `name` - updated course name
  * `code` - updated course code
  * `credits` - updated credits
  * `prerequisites` - optional CSV prerequisite codes
  * `offerings` - optional CSV semester codes
* Responses:
  * 200 - updated course `{id, name, code, credits}`
  * 400 - invalid or missing `id`
  * 500 - internal server error

`DELETE /courses/:id`:
* Deletes a course by internal course ID
* Params:
  * `id` - internal course ID
* Responses:
  * 200 - deletion result
  * 500 - internal server error

`GET /courses/enrollments`:
* Retrieves enrollment counts for a single course over the next four semesters
* Query:
  * `courseCode` - course code to retrieve enrollments for
* Responses:
  * 200 - enrollments object `{enrollments: [ {semester, count}, ... ]}`
  * 400 - missing `courseCode`
  * 500 - internal server error

`GET /courses/enrollments/all`:
* Retrieves enrollment counts for all courses over the next four semesters
* Responses:
  * 200 - enrollments object `{enrollments: [ {course_code, semester, count}, ... ]}`
  * 500 - internal server error

## Graduation Routes
Handles requests related to graduation applications

`GET /graduation`:
* Retrieves graduation applications, filtered by status and limited by role-based access
* Query:
  * `status` - optional, CSV list of statuses (see database schema for values)
* Behavior:
  * Gets all applications from `GraduationModel`
  * Filters by allowed statuses
  * Enforces role-based visibility:
    * Admin / Accounting - can see all matching applications
    * Advisor - can only see applications from students assigned to them
    * Student - can only see their own application
* Responses:
  * 200 - graduation object `{students: [ ...applications ]}`
  * 400 - invalid `status` filter
  * 500 - internal server error

`GET /graduation/graduation-report`:
* Retrieves a graduation report of applications by status
* Query:
  * `status` - optional, CSV list of statuses
* Behavior:
  * Gets all applications from `GraduationModel`
  * Filters by allowed statuses
  * Enforces role-based visibility:
    * Admin / Accounting - can see all matching applications
    * Advisor - can only see applications from students assigned to them
    * Student - forbidden
* Responses:
  * 200 - graduation object `{students: [ ...applications ]}`
  * 400 - invalid `status` filter
  * 403 - forbidden
  * 500 - internal server error

`POST /graduation`:
* Allows a student to apply for graduation
* Body:
  * `programId` - optional program ID
* Behavior:
  * Resolves the current user's `student_id` via `students.user_id = req.user.user_id`
  * Returns 404 if no student is found
  * Calls `GraduationModel` to create a new application
* Access:
  * Requires user authentication
  * Only students can access
* Responses:
  * 200 - created application object
  * 404 - no student record found for current user
  * 500 - internal server error

`PUT /graduation/:id/status`:
* Updates the status of an existing graduation application
* Params:
  * `id` - graduation `application_id`
* Body:
  * `status` - new status value
* Behavior:
  * Validates that `status` is provided
  * Retrieves current user roles via `AccessModel`
  * Looks up the application via `GraduationModel`
  * If found and allowed, updates status via `GraduationModel`
* Access:
  * Admin / Accounting - can update status of any application
  * Advisor - can only update application status from students assigned to them
  * Student - forbidden from updating status
* Responses:
  * 200 - updated application object
  * 400 - missing `status`
  * 403 - forbidden
  * 404 - application not found
  * 500 - internal server error

## Notification Routes
Handles requests related to user notifications

`GET /notifications`:
* Retrieves all notifications for the currently authenticated user
* Behavior:
  * Reads `currentUserId` from `req.user.user_id`
  * Calls `NotificationsModel` to get the user's notifications
  * Returns notifications in a wrapper object `{notifications: [...]}`
* Responses:
  * 200 - notifications returned successfully
  * 401 - user not authenticated
  * 500 - internal server error

`PUT /notifications/:id/read`:
* Updates the read state of a specific notification
* Route params:
  * `id`: notification ID
* Body:
  * `is_read` - required boolean to mark if a notification is read or not
* Behavior:
  * Validates that `is_read` is provided and is a boolean
  * Calls `NotificationsModel` to update the read state
* Responses:
  * 200 - Notification marked as read
  * 400 - missing or non-boolean `is_read`
  * 401 - user not authenticated
  * 404 - notification not found or authorized
  * 500 - internal server error

`DELETE /notifications/:id
* Deletes a specific notification by ID
* Route params:
  * `id` - notification ID
* Behavior:
  * Calls `NotificationsModel` to delete the notification
* Responses
  * 200 - notification deleted successfully
  * 401 - user not authenticated
  * 404 - notification not found or authorized
  * 500 - internal server error

## Program Routes
Handles requests related to the program entity

`GET /programs`:
* Retrieves all programs from the database
* Behavior:
  * Calls `ProgramsModel` to get all programs
  * Returns the full list as JSON
* Access:
  * Public
* Responses:
  * 200 - array of programs returned
  * 500 - internal server error

## Student Routes
Handles requests related to the student entity

`GET /students/search`:
* Searches for students by school ID, name, or phone number
* Query params:
  * `id` or `q1` or `schoolId` - school ID or phone number
  * `name` or `q2` or `q` - full/partial name or phone number
* Behavior:
  * Requires `req.user` (set by auth middleware)
  * If both `id` and `name` are empty, returns 400
  * Attempts student search in this order:
    * `getStudentBySchoolIdAndName(id, name)` if both provided
    * `getStudentBySchoolId(id)` if only ID provided
    * `getStudentByName(name)` if only name provided
  * If no results, falls back to phone search with `getStudentByPhoneNumber(...)` for both `id` and `name`
  * Formats response as: `{id, name, email, phone, student_id}[]`
* Access:
  * Requires authenticated user
  * Admin - can see all matches
  * Advisor - can only see students assigned to them
  * Student / Accounting - Unable to see results
* Responses:
  * 200 - list of visible matching students
  * 400 - missing search parameters (`id` and `name` both empty)
  * 401 - unauthorized user
  * 404 - students not found
  * 500 - internal server error

`GET /students/assigned`:
* Retrieves all students assigned to the logged-in advisor
* Behavior:
  * Uses `req.user.user_id` to find the advisor record
  * Joins `advisors` → `advising_relations` → `students` → `users`
  * Returns students as `{id, name, email, phone, student_id}[]`
* Access:
  * Requires `advisor` role (via `requireAnyRole(['advisor'])`)
* Responses:
  * 200 - list of assigned students
  * 401 - unauthorized user
  * 403 - forbidden user
  * 500 - internal server error

`GET /students/:schoolID`:
* Retrieves a student object by school ID
* Route params:
  * `schoolId` - student's `school_student_id`
* Behavior:
  * Requires `req.user.user_id` to be set via authentication middleware
  * Looks up student via `getStudentBySchoolId(schoolId)`
  * Applies role-based access
* Access:
  * Requires authenticated user
  * Admin - can access any student data
  * Advisor - can access assigned students only
  * Student / Accounting - No access
* Responses:
  * 200 - student data returned
  * 401 - unauthorized user
  * 404 - student not found or advisor has no access
  * 500 - internal server error

`GET /students/:schoolId/degree-plan`:
* Retrieves a student’s degree plan for a given program
* Route params:
  * `schoolId` - student’s school ID
* Query:
  * `programId` - required internal program ID
  * `viewType` - optional, `semester` or `requirements`
* Behavior:
  * Requires `req.user.user_id`
  * Looks up student by `schoolId`
  * Applies role-based access
  * Depending on `viewType`:
    * `requirements` - uses `getDegreePlanByRequirements(student_id, programId)`
    * otherwise - uses `getDegreePlanByStudentId(student_id, programId)`
  * Fetches total required credits via `getTotalProgramRequiredCredits(programId)`
  * Enriches each course with prerequisites, offered semesters, certificate overlaps, and semester options
  * Returns `{ student, programId, viewType, degreePlan, totalRequiredCredits }`
* Access:
  * Requires authenticated user with permission to view that student
  * Admin - can view any degree plan
  * Advisor - can view only advisees’ plans
  * Student - can view only their own plan
  * Others - forbidden
* Responses:
  * 200 - degree plan and metadata returned
  * 400 - missing `programId`
  * 401 - unauthorized user
  * 403 - forbidden
  * 404 - student not found
  * 500 - internal server error

`GET /students/:schoolId/programs`:
* Retrieves all programs associated with a student
* Route params:
  * `schoolId` - student’s school ID
* Behavior:
  * Requires `req.user.user_id`
  * Looks up student by `schoolId`
  * Applies role-based access
  * On success, calls `StudentModel.getProgramsByStudentId(student_id)`
  * Returns `{ student, programs }`
* Access:
  * Requires authenticated user with permission to view that student
  * Admin - can view any student’s programs
  * Advisor - can view programs for advisees only
  * Student - can view only their own programs
  * Others - forbidden
* Responses:
  * 200 - returns `{ student, programs }`
  * 401 - unauthorized user
  * 403 - forbidden
  * 404 - student not found
  * 500 - internal server error

`PATCH /students/:schoolId/programs`:
* Adds a student to a new program
* Route params:
  * `schoolId` - student’s school ID
* Body:
  * `programId` - internal program ID to add
* Behavior:
  * Requires `req.user.user_id`
  * Looks up student by `schoolId`
  * Checks existing programs for the student
  * If already enrolled in `programId`, returns 400
  * On success, calls `addStudentToProgram(student_id, programId)`
  * Returns success message and result
* Access:
  * Only admin can modify student programs in this route
* Responses:
  * 200 - student enrolled in program successfully
  * 400 - student already enrolled in specified program
  * 401 - unauthorized user
  * 403 - forbidden
  * 404 - student not found
  * 500 - internal server error

`DELETE /students/:schoolId/programs`:
* Removes a student from a program
* Route params:
  * `schoolId` - student’s school ID
* Body:
  * `programId` - internal program ID to remove
* Behavior:
  * Requires `req.user.user_id`
  * Looks up student by `schoolId`
  * On success, calls `removeStudentFromProgram(student_id, programId)`
  * If the student is not enrolled in that program, returns 400
  * Otherwise returns success message and result
* Access:
  * Only admin can remove student-program associations
* Responses:
  * 200 - student removed from program successfully
  * 400 - student not enrolled in specified program
  * 401 - unauthorized user
  * 403 - forbidden
  * 404 - student not found
  * 500 - internal server error

`PATCH /students/:schoolId/degree-plan/course`:
* Updates the status (and optionally semester) of a course in a student’s degree plan
* Route params:
  * `schoolId` - student’s school ID
* Body:
  * `courseId` - internal course ID
  * `status` - new course status
  * `semesterId` - internal semester ID (required when `status = 'Planned'`)
  * `programId` - internal program ID
* Behavior:
  * Requires `req.user.user_id`
  * Validates `status` is provided and is one of the allowed values
  * If `status = 'Planned'` and `semesterId` is missing, returns 400
  * Looks up student by `schoolId`, returns 404 if not found
  * Applies role-based access
  * For `Planned` / `In Progress`, checks prerequisites:
    * Fetches prerequisites via `getPrerequisitesForCourse(courseId)`
    * For each prerequisite, gets its status via `getCourseStatus(student_id, prereq.course_id, programId)`
    * Returns 400 if prerequisites are not present or not in a valid status
    * Returns 400 if `semesterId` is earlier than or equal to the prerequisite’s semester
  * For `Completed`, logs a warning if prerequisites are missing but does not block the update
  * Calls `updateCourseStatus(student_id, courseId, status, semesterId, programId)`
* Access:
  * Admin - can update any student’s degree plan
  * Advisor - can update plans only for advisees
  * Student - cannot update their own degree plan via this route
* Responses:
  * 200 - updated degree plan course entry
  * 400 - invalid/missing `status`, missing `semesterId` for `Planned`, or prerequisite/semester constraints not satisfied
  * 401 - unauthorized user
  * 403 - forbidden
  * 404 - student not found or course not found in the degree plan
  * 500 - internal server error

## User Routes
Handles requests related to the user entity

`GET /users/me`:
* Retrieves the currently authenticated user's profile
* Behavior:
  * Reads `user_id` from `req.user.user_id`
  * Calls `UserModel.getUserById` to get core user info
  * Calls `AccessModel.getUserRoles` to get the user's roles
  * Calls `UserModel.getUserPreferences` to get UI preferences
  * Returns:
    * `user_id`, `id` (public_id), `name`, `email`, `phone`, `default_view`, `roles`, and `preferences`
* Access:
  * Requires user authentication (`req.user` must be set)
* Responses:
  * 200 - user profile returned
  * 401 - no authenticated user found in request
  * 404 - user not found
  * 500 - internal server error

`GET /users/search`:
* Searches users by name and/or role
* Query:
  * `q1` - role query (optional)
  * `q2` - name query (optional)
* Behavior:
  * Calls `UserModel.searchUsers(nameQuery, roleQuery)`
  * Formats each user as:
    * `id` - internal user ID
    * `name` - `"Full Name – Role1, Role2"` (roles title-cased, comma-separated; or `"None"`)
    * `public` - public ID
* Access:
  * Public (no auth enforced in this route)
* Responses:
  * 200 - array of formatted user objects
  * 500 - internal server error

`GET /users/roles`:
* Retrieves all available roles
* Behavior:
  * Calls `UserModel.getAllRoles`
  * Returns array of role names
* Responses:
  * 200 - array of roles
  * 500 - internal server error

`GET /users/all`:
* Retrieves all users with their roles
* Behavior:
  * Calls `UserModel.searchUsers('', '')` to fetch all users
  * Formats each user as:
    * `id`, `public`, `name`, `roles` (array of title-cased role names)
* Access:
  * Public (no auth enforced in this route)
* Responses:
  * 200 - array of users with roles
  * 500 - internal server error

`GET /users/:id/roles`:
* Retrieves roles assigned to a specific user
* Route params:
  * `id` - user ID
* Behavior:
  * Calls `UserModel.getUserRoles(id)`
  * Returns array of role names
* Responses:
  * 200 - array of roles
  * 500 - internal server error

`PUT /users/:id/roles`:
* Updates roles for a specific user
* Route params:
  * `id` - user ID
* Body:
  * `roles` - array of role names to assign
* Behavior:
  * Calls `UserModel.updateUserRoles(id, roles)`
  * Returns success flag
* Responses:
  * 200 - `{success: true}`
  * 500 - internal server error

`GET /users/roles/:roleName/permissions`:
* Retrieves permissions for a specific role
* Route params:
  * `roleName` - role name
* Behavior:
  * Calls `UserModel.getRolePermissions(roleName)`
  * Returns array of permission names
* Responses:
  * 200 - array of permissions
  * 500 - internal server error

`POST /users`:
* Adds a new user with specified roles
* Body:
  * `name` - full name
  * `email` - email address
  * `phone` - phone number
  * `password` - plaintext password
  * `roles` - array of role names to assign
  * `default_view` - default role/view name
* Behavior:
  * Calls `UserModel.addUser` to create the user and assign roles/default_view
  * Returns `{ success: true, userId }`
* Responses:
  * 200 - user created successfully
  * 500 - internal server error

`DELETE /users/:id`:
* Deletes a user and their associated roles
* Route params:
  * `id` - user ID
* Behavior:
  * Calls `UserModel.deleteUser(id)`
  * Returns success flag
* Responses:
  * 200 - `{success: true}`
  * 500 - internal server error

`GET /users/permissions`:
* Retrieves all available permissions
* Behavior:
  * Calls `UserModel.getAllPermissions`
  * Maps to array of `permission_name` values
* Responses:
  * 200 - array of permission names
  * 500 - internal server error

`GET /users/:id`:
* Retrieves full details for a specific user by ID
* Route params:
  * `id` - user ID
* Behavior:
  * Calls `UserModel.getUserById(id)`
  * Returns raw user object from the model
* Responses:
  * 200 - user object returned
  * 500 - internal server error

`GET /users/:id/advising`:
* Retrieves advising relationships for a specific user
* Route params:
  * `id` - user ID
* Behavior:
  * Calls `UserModel.getAdvisingRelations(id)`
  * Returns object containing assigned advisors and/or students
* Responses:
  * 200 - advising relations object
  * 500 - internal server error

`POST /users/:id/advising`:
* Updates advising relationships for a specific user
* Route params:
  * `id` - user ID
* Body:
  * `advisorIds` - array of advisor user IDs to assign
  * `studentIds` - array of student user IDs to assign
* Behavior:
  * Calls `UserModel.updateAdvisingRelations(id, advisorIds, studentIds)`
  * Returns success flag
* Responses:
  * 200 - `{success: true}`
  * 500 - internal server error

`PUT /users/:id`:
* Updates user details and default view
* Route params:
  * `id` - user ID
* Body:
  * `name` - full name
  * `email` - email address
  * `phone` - phone number
  * `password` - plaintext password (optional; if provided, will be updated)
  * `default_view` - default role/view name
* Behavior:
  * Calls `UserModel.updateUserDetails(id, name, email, phone, password, default_view)`
  * Returns success flag
* Responses:
  * 200 - `{success: true}`
  * 500 - internal server error

`GET /users/public/:publicId`:
* Retrieves basic user details by public ID
* Route params:
  * `publicId` - public user ID
* Behavior:
  * Calls `UserModel.getUserByPublicId(publicId)`
  * If not found, returns 404
* Responses:
  * 200 - user object `{ user_id, name, ... }`
  * 404 - user not found
  * 500 - internal server error

`GET /users/:id/preferences`:
* Retrieves saved UI preferences for a specific user
* Route params:
  * `id` - user ID
* Behavior:
  * Calls `UserModel.getUserPreferences(id)`
  * Returns `{ theme, font_size_change, font_family }`
* Responses:
  * 200 - preferences object
  * 500 - internal server error

`PUT /users/:id/preferences`:
* Updates UI preferences for a specific user
* Route params:
  * `id` - user ID
* Body:
  * `theme` - theme preference ('light' or 'dark')
  * `font_size_change` - font size adjustment (e.g., '0px', '2px')
  * `font_family` - font family preference (e.g., 'Arial, sans-serif')
* Behavior:
  * Calls `UserModel.updateUserPreferences(id, theme, font_size_change, font_family)`
  * Returns success flag
* Responses:
  * 200 - `{success: true}`
  * 500 - internal server error

`PUT /users/:id/password`:
* Updates the stored password for a specific user
* Route params:
  * `id` - user ID
* Body:
  * `password` - new plaintext password
* Behavior:
  * Calls `UserModel.updateUserPassword(id, password)` (handles hashing internally)
  * Returns success flag
* Responses:
  * 200 - `{success: true}`
  * 500 - internal server error