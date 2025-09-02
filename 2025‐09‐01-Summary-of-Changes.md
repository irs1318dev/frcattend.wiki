## General Restructuring
I Arranged Python code modules into a *model* subpackage and a *view* subpackage.

    * Model subpackage is for program logic that is independent of the user interface. Modules in the *model* folder don't import or refer to any Textual
      modules. In IrsAttend, model code connects to the database, runs SQL queries, generates QR codes, and emails QR codes to users.
    * The view subpackage defines the user interface. Every bit of code that defines a UI widget or screen is part of the view.

This approach has a couple benefits.
1. The program's behavior is easier to understand. Even in Textual, user-interface code can get verbose. The application is hard to understand if tricky bits of program logic are embedded in a big pile of UI code. Putting the tricky bits that are not related to the UI in their own modules in the *model* section makes the program more readable.
2. The program is easier to test. Automated tests provide the most value when they test important program logic (i.e., the tricky bits). UI code is difficult (but not impossible) to test with automated tests, so if crucial program logic is embedded in UI code, then it's hard to test.

Our architecture is an example of a 2-tiered architecture. Nowadays it seems like 3-tiered architectures are more common. If we wanted to use a 3-tier architecture for IrsAttend, I would recommend model-view-viewmodel. But there's a steep learning curve required to understand what goes in the viewmodel tier and IrsAttend is simple enough that we just don't need the extra complexity.

### Architecture References

* https://en.wikipedia.org/wiki/Multitier_architecture
* https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93viewmodel

## Changed Student ID Format
The student-id format is now <last-name>-<first-name>-<grad-year>-NNN where NNN is a randomly chosen 3-digit number.
    * The risk of having duplicate student IDs (students with same first name, last name, and grad year) is already quite low. Adding a random 3-digit integer to the student-id practically eliminates the risk.
    * Having a random number at the end of the student-id makes it harder for students to guess other student's IDs.
    * We can still tell which ID goes with which student by looking at the ID.

## Added a Main Screen
IrsAttend no longer starts up in QR-scanning mode. Instead, the user sees a general-purpose navigation screen that allows them to choose a configuration file and choose or create a database file.

## Replaced Braille Camera View with OpenCV Window

The OpenCV window requires less code, uses less resources, and is easier to maintain than the Braille window.

## Google Style Guide Updates
I like Python code to comply with the [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html). Mostly I just fixed the style-guide violations in the imports (see https://google.github.io/styleguide/pyguide.html#s2.2-imports).

 