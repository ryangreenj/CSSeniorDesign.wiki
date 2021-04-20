# Interface Design
Below we detail the final design of our User Interface, and compare it to our initial mockups beneath that.

### Login/Home Screen
This screen has remained consistent with out initial ideas.
![](https://github.com/ryangreenj/CSSeniorDesign/blob/master/Assignments/UIFinal/Login.png)
### Class List Screen
Instead of separate student/instructor class types, we combined them and let both create/enroll in classes.
![](https://github.com/ryangreenj/CSSeniorDesign/blob/master/Assignments/UIFinal/ClassList.png)
### Owned Class Detail Screen
This is the class detail page for owned classes, including enroll code and session list.
![](https://github.com/ryangreenj/CSSeniorDesign/blob/master/Assignments/UIFinal/ClassDetail.png)
### Session Detail Screen
Details about the session, as well as the promptlet list for the session.
![](https://github.com/ryangreenj/CSSeniorDesign/blob/master/Assignments/UIFinal/SessionDetail.png)
### Create Promptlet Screen
Dialog to create a promptlet with the different types available and live preview on the right.
![](https://github.com/ryangreenj/CSSeniorDesign/blob/master/Assignments/UIFinal/CreatePromptlet.png)
### Instructor/Student Side-by-Side
Instructor/Class owner (left) making promptlets available and they appear in the student view to answer on the right.
![](https://github.com/ryangreenj/CSSeniorDesign/blob/master/Assignments/UIFinal/InstructorStudentView.png)
### Promptlet Results Screen
Promptlet detail page, showing the promptlet and interactive result displays.
![](https://github.com/ryangreenj/CSSeniorDesign/blob/master/Assignments/UIFinal/PromptletResults.png)
### Student Class View
Full student view of an enrolled class with four active promptlets.
![](https://github.com/ryangreenj/CSSeniorDesign/blob/master/Assignments/UIFinal/StudentView.png)


***


# Design Mockup
We have created a document describing the user interaction flows within our application. We have also created mock designs for our interface.

## Deliverable
For our project, we want to deliver a web-application that will act as a supplement to existing remote lecture software. This application will be similar to Kahoot in that it is a web-app where instructors can prepare prompts before lecture to use during the lecture. Students can connect to the service from their phones and interact with the prompts. It is different from Kahoot in that it is focused more on classroom interactions, engaging students, and giving the instructor feedback rather than solely timed trivia.

### Educator using the application:
1. Educator logs into the service
2. Greeted with a screen that shows their courses, click a course to open it. Can add and modify courses from this screen.
3. In each class, there are “lecture” objects displayed that the educator creates. They can click an “Add” button to start preparing for a new lecture or open a previous lecture supplement that they have prepared.
4. Inside each lecture will contain “prompt” objects and other settings that the educator can configure (if/how attendance is taken etc.). Prompts can be modified here or enabled and sent out to students. Once students complete the prompts, educators can view results in meaningful ways.

### Prompts:
1. Educator will prepare a lecture by configuring settings and adding prompts. Prompts can include any type of question (multiple choice, T/F, extended response) as well as other interactive elements. Prompts can be configured to be sent out at any time or be always available to students (a prompt to get educator’s attention for example). Prompts can have options such as if they are timed or unlimited, answered anonymously, required or optional, etc.
2. Prompts can be “dynamic” or “static”. If they are dynamic, the educator chooses when to send them out, and the students may have a limited time to respond to them. Educators can also configure static prompts for students to interact with. These static prompts are available to students at all times throughout the lecture. Some ideas for static prompts are a hand-raise button to get the educator’s attention, as well as a question box to submit straight to the educator.

### Student using the application:
1. Student logs into the service
2. Greeted with a student version of the course list page, click a course to open it. Students can add courses by entering a course code provided by their instructor. Students can also modify or remove classes from this page.
3. If a course is opened and is “active” (the educator has enabled the lecture session), clicking on the course will bring the student to an Active Session screen where they will be able to interact with prompts.
4. When done, the student logs out or closes the page.

### Using courses list page:
1. Educators and students will both be able to add, modify, and remove courses in their list.
2. Educators will be able to create new courses, specifying the name and other options. After configuring the course, a class code will be generated that they can send out to students, so students can add the class.

### Educators modifying courses:
1. From the course page (upon clicking a course from the list), educators will be able to modify lectures and options for their course.
2. They will be able to view past sessions (lectures) and view the data for those sessions.
3. They will be able to view/edit currently planned sessions that they have created, and create/plan new ones. Clicking on a session will open that session page for the educator.
4. Educators will be able to view the list of students enrolled in their class, those that have entered the class code.

### Educators viewing responses and data:
1. After receiving responses for a prompt from students, or upon viewing prompts of previous sessions, educators are able to view results.
2. Responses will be displayed in a way that is easy to interpret and meaningful to the instructor. Some displays include all responses, aggregate data, bar chart, pie charts, etc.

## Interface Mockup Design
To create these mockups, we used a free service called [projector.com](https://projector.com).

### Login/Main Screen
![](https://github.com/ryangreenj/CSSeniorDesign/blob/master/Assignments/DesignMockup/scene-0.png)
### Educator Course Screen
![](https://github.com/ryangreenj/CSSeniorDesign/blob/master/Assignments/DesignMockup/scene-1.png)
### Educator Lecture/Session Screen
![](https://github.com/ryangreenj/CSSeniorDesign/blob/master/Assignments/DesignMockup/scene-2.png)
### Educator Data Analysis Screen
![](https://github.com/ryangreenj/CSSeniorDesign/blob/master/Assignments/DesignMockup/scene-3.png)
### Student Course List Screen
![](https://github.com/ryangreenj/CSSeniorDesign/blob/master/Assignments/DesignMockup/scene-4.png)
### Student Active Session Screen (Interact with prompts)
![](https://github.com/ryangreenj/CSSeniorDesign/blob/master/Assignments/DesignMockup/scene-5.png)