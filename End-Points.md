## Authorization
### POST - /authorize
 - Purpose: Authorize existing user
 - Request:
   - Headers: `{Content-Type: application/json}`
   - Body: `{"username": "<user_name>","password":"<password>"}`
 - Response: 
   - Code: OK - 200
   - Body:
        ```
        {
            "jwt":"<jwt_token>",
            "userResponse": {
                "id": "<user_id>",
                "username": "<user_name",
                "enabled": true | false,
                "accountNonExpired": true | false,
                "accountNonLocked": true | false,
                "credentialsNonExpired": true | false
            }
        }
        ```
## User
### POST - /user
 - Purpose: Create new user
 - Request:
   - Headers: `{Content-Type: application/json}`
   - Body: `{"username": "<user_name>","password":"<pasword>"}`
 - Response: 
   - Code: CREATED - 201
### GET - /user/all
 - Purpose: Get list of all users
 - Request:
   - Headers: `{Content-Type: application/json, Authorization: Bearer <jwt>}`
   - Body: `{}`
 - Response: 
   - Code: OK - 200
   - Body: 
       ```
       [
           {
               "id": "<user_id_1>",
               "username": "<user_name_1>"
           },
           ...,
           {
               "id": "<user_id_N>",
               "username": "<user_name_N"
           }
       ]
       ```
## Course
### POST - /course
 - Purpose: Create new course
 - Request:
   - Headers: `{Content-Type: application/json, Authorization: Bearer <jwt>}`
   - Body: `{"courseName": "<course_name>"}`
 - Response: 
   - Code: CREATED - 201
   - Body: TODO - RETURN CourseResponse
### GET - /course
 - Purpose: Get list of courses based off course ids
 - Request:
   - Headers: `{Content-Type: application/json, Authorization: Bearer <jwt>}`
   - Body: `{"ids":["<course_id_1>",...,"<course_id_N>"]}`
 - Response: 
   - Code: OK - 200
   - Body:
        ```
        [
            {
                "id": "<course_id_1>",
                "className": "<course_name_1>",
                "sessionIds": [
                    "<course_1_session_id_1>"
                ]
            },
            ...,
            {
                "id": "<course_id_N>",
                "className": "<course_name_N>",
                "sessionIds": [
                    "<course_N_session_id_1>",
                    ...,
                    "course_N_session_id_N"
                ]
            }
        ]
        ```
### GET - /course/all
 - Purpose: Get list of all courses
 - Request:
   - Headers: `{Content-Type: application/json, Authorization: Bearer <jwt>}`
   - Body: `{}`
 - Response: 
   - Code: OK - 200
   - Body:
        ```
        [
            {
                "id": "<course_id_1>",
                "className": "<course_name_1>",
                "sessionIds": [
                    "<course_1_session_id_1>"
                ]
            },
            ...,
            {
                "id": "<course_id_N>",
                "className": "<course_name_N>",
                "sessionIds": [
                    "<course_N_session_id_1>",
                    ...,
                    "<course_N_session_id_N>"
                ]
            }
        ]
        ```
## Session
### POST - /course/session
 - Purpose: Create new session
 - Request:
   - Headers: `{Content-Type: application/json, Authorization: Bearer <jwt>}`
   - Body: `{"courseId":"<course_id>","sessionName":"<session_name>"}`
 - Response: 
   - Code: CREATED - 201
   - Body: TODO - RETURN CourseResponse
### GET - /course/session
 - Purpose: Get sessions from session ids
 - Request:
   - Headers: `{Content-Type: application/json, Authorization: Bearer <jwt>}`
   - Body: `{"ids":["<session_id_1>",...,"<session_id_N>"]}`
 - Response: 
   - Code: OK - 200
   - Body:
        ```
        [
            {
                "id": "<session_id_1>",
                "sessionName": "<session_name_1>",
                "promptletIds": [
                    "<session_1_promptlet_id_1>"
                ]
            },
            ...,
            {
                "id": "<session_id_N>",
                "sessionName": "<session_name_N>",
                "promptletIds": [
                    "<session_N_promptlet_id_1>",
                    ...,
                    "<session_N_promptlet_id_N>"
                ]
            }
        ]
        ```