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
   - Body: `<id>`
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
## Promptlet
### POST - /course/session/promptlet
 - Purpose: Create new promptlet
 - Request:
   - Headers: `{Content-Type: application/json, Authorization: Bearer <jwt>}`
   - Body: 
        ```
        {
             "sessionId": "<session_id>",
             "prompt": "<prompt>",
             "promptlet_type": "OPEN_RESPONSE" | "MULTI_RESPONSE" | "MULTI_CHOICE" | "SLIDER",
             "answerPool": [
                 "<answer_1>",
                 ... ,
                 "<answer_N>"
             ],
             "correctAnswer": [
                 "<correct_answer_1>",
                 ... ,
                 "<correct_answer_N>"
             ]
        }   
        ```
 - Response: 
   - Code: CREATED - 201
   - Body: `<promptlet_id>`
### GET - /course/session/promptlet
 - Purpose: Get list of promptlets by ids
 - Request:
   - Headers: `{Content-Type: application/json, Authorization: Bearer <jwt>}`
   - Body: `{"ids":["<promptlet_id_1>",...,"<promptlet_id_N>"]}`
 - Response: 
   - Code: OK - 200
   - Body: 
        ```
        [
            {
                "id": "<promptlet_id_1>",
                "prompt": "<prompt_1>",
                "promptlet_type": "OPEN_RESPONSE" | "MULTI_RESPONSE" | "MULTI_CHOICE" | "SLIDER",
                "responsePool": [
                     "<promptlet_1_response_1>",
                     ... ,
                     "<promptlet_1_response_N>"
                ],
                "correctAnswer": [
                     "<promptlet_1_correct_answer_1>",
                     ... ,
                     "<promptlet_1_correct_answer_N>"
                ],
                "userResponses": [
                     "<promptlet_1_user_response_1>",
                     ... ,
                     "<promptlet_1_user_response_N>"
                ]
            },
            ...,
            {
                "id": "<promptlet_id_N>",
                "prompt": "<prompt_N>",
                "promptlet_type": "OPEN_RESPONSE" | "MULTI_RESPONSE" | "MULTI_CHOICE" | "SLIDER",
                "responsePool": [
                     "<promptlet_N_response_1>",
                     ... ,
                     "<promptlet_N_response_N>"
                ],
                "correctAnswer": [
                     "<promptlet_N_correct_answer_1>",
                     ... ,
                     "<promptlet_N_correct_answer_N>"
                ],
                "userResponses": [
                     "<promptlet_N_user_response_1>",
                     ... ,
                     "<promptlet_N_user_response_N>"
                ]
            }
        ]
        ```
## Profile
### POST - /profile
 - Purpose: Create new profile
 - Request:
   - Headers: `{Content-Type: application/json, Authorization: Bearer <jwt>}`
   - Body: `{"username":<username>}`
 - Response: 
   - Code: CREATED - 201
   - Body: `{"id":<profile_id>}`
### GET - /profile
 - Purpose: Get profile by id
 - Request:
   - Headers: `{Content-Type: application/json, Authorization: Bearer <jwt>}`
   - Body: `{"id":<id>}`
 - Response: 
   - Code: OK - 200
   - Body: 
        ```
        {
            "id": "<id>",
            "username": "<username>",
            "coursesEnrolled": [
                "<course_id_1",
                ...,
                "<course_id_N>
            ],
            "coursesOwned": [
                "<course_id_1",
                ...,
                "<course_id_N>
            ]
        }
        ```
### POST - /profile/join
 - Purpose: Join a course that has already been created
 - Request:
   - Headers: `{Content-Type: application/json, Authorization: Bearer <jwt>}`
   - Body: `{"profileId":<profile_id>, "courseId":<course_id>}`
 - Response: 
   - Code: OK - 200
   - Body: None
### POST - /profile/create
 - Purpose: Join a course that you have created or are an administrator for 
 - Request:
   - Headers: `{Content-Type: application/json, Authorization: Bearer <jwt>}`
   - Body: `{"profileId":<profile_id>, "courseId":<course_id>}`
 - Response: 
   - Code: OK - 200
   - Body: None