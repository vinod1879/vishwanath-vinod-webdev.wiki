### Description

My project is to build a web application to serve as a course website to be used by students and teachers. It will allow teachers to provide a course map to current and prospective students, and to add course material, schedules and grades. Students will be able to view relevant material, receive updates/notifications and participate in discussions. 

### Domain Objects

1. Course
1. User
1. Schedule

### Human Users

1. Teachers
1. Students
1. Teaching Assistants

### Goals

1. Teachers: Post material, grade students, answer student questions
1. Students: Receive grades, track course, communicate and help other students
1. Teaching Assistants: Grade students, answer student questions, collaborate with teachers & other TA's

### User relationships to other users

1. Teachers:
   - Teachers can assign and un-assign TA's to a course
   - Teachers can add and remove students from a course
1. Students:
   - communicate with teachers
   - communicate with students
1. Teaching Assistants:
   - communicate with teachers
   - communicate with students

### User relationships to Domain Objects
1. Teachers: 
   - teachers are assigned to multiple courses
   - teachers add modules/schedules and other course material
   - teachers assign grades to students in a course

2. Students:
   - students are assigned to one or many courses
   - students ask questions
   - students are assigned grades

3. Teaching Assistant:
   - teaching assistants are assigned to one or many courses
   - teaching assistants grade students in courses they are assigned
   - teaching assistants answer student questions

### Domain Objects relationship to other domain objects

1. Course:
   - a course consists of users (with roles such as teacher, student etc.)
   - a course consists of material (modules, schedules etc.)
   - a course consists of a discussion form (where students ask questions etc.)

2. User:
   - a user is assigned to courses
   - a user creates course material

3. Schedule:
   - a schedule belongs to a course
   - a schedule consists of course-material
