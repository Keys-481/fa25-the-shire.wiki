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
Handles requests related to comments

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
    * Admin: can comment on any student
    * Advisor: can comment only on students they advise
    * Student: can comment only on their own degree plan
  * Trims `commentText` and creates comment using `CommentModel`
* Responses:
  * 201 - comment created, returns the created comment object
  * 400 - missing required fields
  * 403 - user is not allowed to comment on degree plan
  * 404 - student not found
  * 500 - internal server error

## Student Routes
Handles requests related to the student entity

`GET /students/:schoolID`:
* Retrieves a student object by school ID
  * `{ student_id, school_student_id, user_id, program_id }`
* Requires `req.user` to be set via authentication middleware
* Access:
  * Admin: can access any student data
  * Advisor: can access assigned students only
* Responses:
  * 200 - student data returned
  * 404 - student not found or advisor has no access
  * 401 - unauthorized user
  * 500 - internal server error
