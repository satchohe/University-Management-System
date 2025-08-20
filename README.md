University Management App
=========================

This is an Android application for managing courses and students within a university setting. It allows staff to view course details, enrol students, and manage student information.

Features
--------

*   **View Courses**: See a list of all available courses.
    
*   **View Course Details**: Tap on a course to view its details, including the course code, name, lecturer, and a list of enrolled students.
    
*   **Add Students**: Enrol new students into a course. The app validates the student's name, email, and matriculation number to ensure data integrity.
    
*   **Edit Student Details**: Update the information for an existing student, such as their name, email, or matriculation number.
    
*   **Remove Students**: Remove a student's enrolment from a specific course.
    
*   **Persistent Data Storage**: Uses a local database (Room) to store and manage all student, course, and enrolment data, ensuring data is retained between sessions.
    

Project Structure
-----------------

The application follows a standard Android architecture using ViewModel and LiveData for managing UI-related data and communication between different components.

*   uk.edu.le.Part2.AddStudentActivity: Handles the user interface for adding a new student to a course. It validates user input before saving the data.
    
*   uk.edu.le.Part2.CourseDetailsActivity: Displays the details of a specific course, including the list of enrolled students. It also handles the process of adding new students to the course and observing the student data.
    
*   uk.edu.le.Part2.EditStudentActivity: Manages the user interface for editing an existing student's details. It includes input validation to prevent errors.
    
*   uk.edu.le.Part2.StudentDetailsActivity: Shows the details for a selected student. It provides options to edit or remove the student from the course.
    
*   uk.edu.le.Part2.database: Contains the data models and DAO (Data Access Object) interfaces for the app's Room database. It includes Student, Course, and Enrollment entities, as well as the AppDatabase class for database creation and management.
    

Getting Started
---------------

### Prerequisites

*   Android Studio
    
*   An Android device or emulator with API level 21 or higher.
    

### Installation

1.  Bashgit clone \[repository-url\]
    
2.  Open the project in Android Studio.
    
3.  Build and run the app on your device or an emulator.
    

Usage
-----

*   Navigate through the list of courses on the main screen.
    
*   Select a course to see the enrolled students.
    
*   Use the **floating action button** (FAB) to add a new student.
    
*   Select a student to view their details and access options to **edit** or **remove** them from the course.
    

Technologies Used
-----------------

*   **Language**: Java
    
*   **UI Framework**: Android SDK
    
*   **Database**: Room Persistence Library
    
*   **Architecture**: Android Architecture Components (ViewModel, LiveData)
