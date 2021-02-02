## Authorization
### POST - /authorize
 - Purpose: Authorize existing user
 - Request:
   - Headers: `{Content-Type: application/json}`
   - Body: `{"username": "<username>","password":"<pasword>"}`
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
   - Body: `{"username": "<username>","password":"<pasword>"}`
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
           {
               "id": "<user_id_2>",
               "username": "<user_name_2"
           }
       ]
       ```
    
