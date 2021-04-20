## Overall Test Plan

In order to verify the functionality of our project, we plan to utilize a two-prong approach: Unit test all individual modules of work that pertain to data and logic flow and End-to-End testing of total functionality. Unit testing will cover all modules and shall be added to all new code that changes the functionality of the application, so front-end styling and data display can be ignored. Running tests with code coverage, we plan to verify that all functional code is tested. End-to-end testing will be completed before any changes made on a branch are merged, and just need to demonstrate that both the new functionality works as intended and no old functionality was broken.

## Results
| Test      | Description | Result | Notes |
| --- | --- | --- | --- |
| E2E #1      | Prove student is be able to create a new student account. | Pass |
| E2E #2      | Prove instructor can create a new Instructor account. | Obsolete | We only have one type of account now. |
| E2E #3      | Prove user can use their credentials to log in. | Pass |
| E2E #4      | Prove teacher can create new course. | Pass |
| E2E #5      | Prove student can enroll in a class. | Pass | 
| Unit #1     | Prove course data is returned with PUT /course. | Pass |     
| Unit #2     | Prove new course is created in data base with POST /course. | Pass |     
| Unit #3     | Prove session data is returned with PUT /course/session. | Pass |    
| Unit #4     | Prove new session is created in data base with POST /course/session. | Pass |   
| Unit #5     | Prove new user is created in data base with POST /user. | Pass |   

