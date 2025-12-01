XYZ SCHOOL MANAGEMENT SYSTEM
PROJECT DOCUMENTATION
Name: Stacey
Class: Level 4 Software Development
Subject: DEVELOP BACKEND SYSTEM

TABLE OF CONTENTS
Introduction:
1.Problem Statement
2.Objectives
3.Scope of the System
4.System Users
5.Functional Requirements
6.Non-Functional Requirements
7.ERD (Entity Relationship Diagram) Description
8.Database Tables
9.Conclusion

1. INTRODUCTION
XYZ School Management System is developed to manage student data, subjects, professors, classes, and enrollment processes in a simple and automated way. It replaces manual paperwork with a digital system.

2. PROBLEM STATEMENT
The current manual method causes:
1.Data loss
2.Poor data accuracy
3.Hard time updating student/class records
4.Slow searching and reporting
5.A computerized system is needed.

3. OBJECTIVES
1. Store and manage student details
2. Manage professors and subjects they teach
4.  Handle class schedules and student enrollment
5. Provide quick access to academic information

4. SCOPE OF THE SYSTEM
This system includes:
1.Student registration
2.Assigning subjects to professors
3.Creating classes
4.Enrolling students into classes
5.It does NOT include:
6.Fee management
7.Examination grading
8.Attendance tracking

5. SYSTEM USERS
User Type	Role
Admin	Manage all system operations
Professor	View and manage subjects/classes
Student	Only view personal class info

6. FUNCTIONAL REQUIREMENTS
The system must allow CRUD operations on:
1.Students
2.Professors
3.Subjects
4.Classes
5.Enrollment records
6.System must validate required data before saving


7. NON-FUNCTIONAL REQUIREMENTS
1. System must be secure from unauthorized access
2. Fast searching and updating of records
3. System should be user friendly and reliable

8. ERD DESCRIPTION
Entities:
1.Student 
2.Professor 
3.Subject 
4.Class 
5.ClassStudent 
Relationships:
1.One professor teaches many subjects
2.Each subject can have multiple classes
3.One class contains multiple students

9. DATABASE TABLES
Table	Primary Key	Description
Student	StudentID	Stores student details
Professor	ProfessorID	Stores professor details
Subject	SubjectCode	Stores subject info and assigned professor
Class	ClassID	Stores class schedule
ClassStudent	(ClassID, StudentID)	Links students with classes

10. CONCLUSION
The XYZ School Management System enhances data management, reduces errors, and improves academic operations by digitizing school processes.
