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
