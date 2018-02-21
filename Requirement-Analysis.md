# Attendance Management System

## **I. Stakeholder Identification**

* **Admin**: Admin's role is to add/remove faculty or students to and generate timetable. 
* **Faculty**: The primary role of a faculty member is to add/remove students in their courses and mark the attendance of the students.
* **Student**: The main role of the students is to view their attendance statistics/reports by logging into their respective accounts.

## **II. Product Backlog**
Product Backlog is simply a list of all things that needs to be done within the project.

### **Features**

This application mainly contains three types of modules. The following are module features with their priorities :


**ADMIN FEATURES**
* Admin is having all the authority rights on both Faculty and Student.
* Initially the application will be started by logging in the admin with his default user id and password.(1)
* Admin can modify his userID and password.(2) 
* Admin provides default username and passwords to faculty and Students.(3) 
* After logging in to the application, new web page will be appeared with Add/remove/modify Faculty, generate/modify timetable and View Attendance options.(4)
* Admin can add/remove/modify courses of the institute by giving Faculty information like Course name, course id, Instructor with submit button.(5)
* Admin will add faculty by giving Faculty information like Faculty name, mobile number, email,
Subject, with Submit button.(6)
* Admin can also remove or modify a faculty member details.(7)
* Admin can also add Students enrolled in the Institute with information like Student name, mobile number, email,
Subject, with Submit button.(8)
* Admin can also remove or modify a student details.(9)
* Admin allots courses to faculty members.(10)
* Admin can generates or modify the time table of institute and displays it.(11) 
* After adding Faculty and Students, his/her userId and password will be sent to his email so that they can login to the application with that id and password.(12)
* Next, When Admin clicks on View attendance report(of faculty or student), a new web page will be displayed with total attendance information.(13)
* Admin can send notices/warnings to students through email or mobile.(14)


**FACULTY FEATURES**
* Faculty member can change their default generated password and even can acquire new password in case they forget their password by clicking **Forgot password feature** option followed by verification process by email or mobile.(1)
* Faculty can directly login to the application with their useId and password having Submit buttons and all the faculty controlled functions will be displayed.(2)
* Faculty can also add Students enrolled in his course.(3)
* Faculty can also remove or modify a student details.(4)
* When a Faculty member clicks on Mycourses, all the courses taught by faculty will be displayed.(3)
* When Faculty clicks View Attendance, another web page will be appeared with all the courses under his/her teaching.(4)
* Now when faculty selects the course and views report, attendance report of students with Year, Semester, Course, Branch will be displayed.(5)
* Also, a Faculty can search a particular student roll number and he can view the attendance information of that student.(7)
* Also, a Faculty can search a particular courseId and he can view the attendance information of all students enrolled in that course.(8)
* Attendance reports will be generated in 3 types: today's day reports, weekly reports and monthly reports.(9)
* Faculty can manage leaves through email requests.(10)
* Faculty can view his attendance report.(11)
* Faculty can view institute Timetable.(12)
* Faculty can view his profile.(13)
* Faculty can view Student profile.(14)
* Faculty can send notices/warnings to students through email or mobile.(15)

**STUDENT FEATURES**

* A Student can change their default generated password and even can acquire new password in case they forget their password by clicking **Forgot password feature** option followed by verification process by email or mobile.(1)
* Student will be directly login to the application with their own user id and password having Submit buttons all the  controlled functions will be displayed.(2)
* When a student clicks on courses enrolled, all the enrolled courses will be displayed.(3)
* Now, when a student selects a particular course and views report, attendance report of the student with Year, Semester, Course, Branch will be displayed.(4)
* Attendance reports will be generated in 3 types: today's day reports, weekly reports and monthly reports.(5)
* Student can manage leaves through email requests.(6)
* Student can view profiles of the Instructor/faculty members.(7)
* Student can view his profile.(8)
* Student can view institute Timetable.(9)
* Student can send queries or contact faculty members through email.(10)


### **III. Technology Requirements**

* **HTML**: Page layout will be designed in HTML.
* **CSS**: CSS will be used for all the designing part.
* **JavaScript** : All the validation tasks and animations has been developed by
JavaScript.
* **MySQL**: MySQL will be used as the database for the project.
* **Django**: Project will be developed over django framework

### **IV. Use Case Diagrams**
**Admin UseCase diagram**
![Admin UseCase diagram](https://github.com/srikanth-menda-97/attendance_management_system/blob/master/Use%20case%20Diagrams/AdminUseCaseDiagram.png)

**Faculty UseCase diagram**
![Faculty UseCase diagram](https://github.com/srikanth-menda-97/attendance_management_system/blob/master/Use%20case%20Diagrams/FacultyUseCaseDiagram.png)

**Student UseCase diagram**
![Student UseCase diagram](https://github.com/srikanth-menda-97/attendance_management_system/blob/master/Use%20case%20Diagrams/StudentUseCaseDiagram.png)

### **V. Class Diagram**

![Class Diagram](https://github.com/srikanth-menda-97/attendance_management_system/blob/master/Class%20diagram/ClassDiagram.png)

### **VI. State Diagram**

![State Diagram](https://github.com/srikanth-menda-97/attendance_management_system/blob/master/State%20diagram/System%20State%20Diagram.png)

### **VII. Activity Diagrams**
**Admin activity diagram**
![Admin activity diagram](https://github.com/srikanth-menda-97/attendance_management_system/blob/master/activity%20diagrams/Admin%20activity%20diagram.jpg)

**Faculty activity diagram**
![Faculty activity diagram](https://github.com/srikanth-menda-97/attendance_management_system/blob/master/activity%20diagrams/Faculty%20activity%20diagram.jpg)

**Student activity diagram**
![Student activity diagram](https://github.com/srikanth-menda-97/attendance_management_system/blob/master/activity%20diagrams/Student%20activity%20diagram.jpg)

### **VIII. Sequence Diagram**

![Sequence diagram](https://github.com/srikanth-menda-97/attendance_management_system/blob/master/sequence_diagram/SEQUENCE_DIAGRAM.jpg)

### **IX. Data Flow Diagrams**
**0-level data flow diagram**'
![0-levelDFD](https://github.com/srikanth-menda-97/attendance_management_system/blob/master/Data%20flow%20diagrams/0-levelDFD.jpg)

**2-level data flow diagrams**

**Admin data flow diagram**
![AdminDFD](https://github.com/srikanth-menda-97/attendance_management_system/blob/master/Data%20flow%20diagrams/adminDFD.jpg)

**Faculty data flow diagram**
![FacultyDFD](https://github.com/srikanth-menda-97/attendance_management_system/blob/master/Data%20flow%20diagrams/facultyDFD.jpg)

**Student data flow diagram**
![StudentDFD](https://github.com/srikanth-menda-97/attendance_management_system/blob/master/Data%20flow%20diagrams/studentDFD.jpg)

### **X. Entity Relationship(ER) Diagram**

![ER diagram](https://github.com/srikanth-menda-97/attendance_management_system/blob/master/ER_diagram/ERdiagram.jpg)

### **XI. Collaboration Diagram**

![Collaboration diagram](https://github.com/srikanth-menda-97/attendance_management_system/blob/master/Collaboration%20diagram/CollaborationDiagram.jpg)

