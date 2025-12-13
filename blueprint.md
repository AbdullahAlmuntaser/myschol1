# blueprint.md

## Overview
This document outlines the project's purpose and a detailed history of all features, styles, and designs implemented in this comprehensive School Management mobile application.

## Project Outline

This is a complete school management system built using Flutter. The application is designed with a clean, modern, and user-friendly interface that is fully localized in Arabic.

### Core Features:
- **User Authentication:** Secure login and registration for different user roles (Admin, Teacher, Student, Parent).
- **Dashboard:** A central hub displaying key information and navigation to different modules.
- **Student Affairs:** Comprehensive management of student data, including adding, editing, and viewing student profiles.
- **Academic Year Management:** Ability to define and manage academic years.
- **Class & Subject Management:** Tools to create and organize classes and subjects.
- **Teacher Management:** A module for managing teacher profiles and assignments.
- **Timetable:** A visual schedule for classes, with support for adding and editing sessions.
- **Library Management:** A system to track books and borrowing records.
- **Events Calendar:** An interactive calendar to manage and display school events.
- **Leave Management:** A workflow for staff and students to request and manage leave.
- **Staff Management:** Module for handling non-teaching staff information.
- **Parent & Student Portals:** Dedicated interfaces for parents and students to view relevant information like grades and attendance.
- **Local Database:** Utilizes SQLite for persistent on-device storage.
- **Notifications:** Integrated local notifications for reminders and alerts.
- **Biometric Authentication:** Secure access using local device authentication.
- **AI Chat:** An integrated chat screen powered by generative AI.
- **Reporting:** Generation of various reports (e.g., student results).

### Design & Style:
- **Theme:** A custom, modern theme with both Light and Dark modes.
- **Typography:** Uses the `google_fonts` package for clean and readable Arabic text.
- **Localization:** Full Right-to-Left (RTL) support and Arabic language strings throughout the app.
- **UI Components:** Consistent use of Material Design components, styled for a cohesive look and feel. Dialogs, buttons, and input fields are all designed to be intuitive.

## Current Task

### Goal
Implement a semester-based grading system to replace the current single-grade system.

### Plan
1.  **Update Database (`database_helper.dart`):**
    *   Modify the `grades` table schema.
    *   Replace the single `grade` column with `semester1Grade` (REAL) and `semester2Grade` (REAL) to store grades for each semester separately.
2.  **Update Data Model (`grade_model.dart`):**
    *   Adapt the `Grade` model to include `semester1Grade` and `semester2Grade` fields.
    *   Introduce a calculated getter `finalGrade` that computes the average of the two semesters.
    *   Update the `fromMap` and `toMap` methods to reflect the new structure.
3.  **Update UI - Bulk Entry (`grades_bulk_entry_tab.dart`):**
    *   In the `_buildGradeRow` widget, replace the single `TextFormField` with two separate `TextFormField`s for "الفصل الأول" and "الفصل الثاني".
    *   Display the calculated `finalGrade` in a non-editable `Text` widget.
    *   Update the `onSaved` callbacks to save the grades to the correct semester fields in the `Grade` object.
4.  **Update UI - Student Results (`student_results_tab.dart`):**
    *   Modify the `DataTable` to include columns for "درجة الفصل الأول", "درجة الفصل الثاني", and "النتيجة النهائية".
    *   Display the respective values from the `Grade` object in these columns.
5.  **Update UI - Edit Dialog (`add_edit_grade_dialog.dart`):**
    *   Update the dialog to show two input fields for semester 1 and semester 2 grades.
    *   Modify the logic to save the updated grades correctly.
6.  **Update Provider (`grade_provider.dart`):**
    *   Adjust the `addOrUpdateGrade` and `getGradesForStudent` methods to work with the new two-semester grade structure.

### Status
Plan has been defined. Starting implementation.
