Textual apps can have multiple screens. See https://textual.textualize.io/guide/screens/.

This page describes the screens available in IRSAttend and how they link to each other.

### 1. Intro Screen
The first screen that's displayed on app startup. It doesn't do much right now (just displays the config settings). In the future it should support these actions:
* Load a different config file.
* Open a different database file or create a new database.
* Switch to the take-attendance screen, which reads student QR codes and creates attendance records.
* Switch to the attendance-management screen.

### 2. Take-Attendance Screen
* Open a webcamera window and record attendance based on identifying QR codes.
* Show list of students who have signed in for current meeting.
* A password is required to leave this screen.

### 3.  Attendance Data Screen
* Review student and event attendance totals.

## Related Python Modules
* irsattend.main
* Everything in irsattend.ui

