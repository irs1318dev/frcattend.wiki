Updated on Sep 1 2025

1. Organize the TCSS Files.
    * There are some places where CSS settings in main.tcss are overriding other CSS settings, but the probably shouldn't be overriding them.
    * CSS settings for the CSV and edit-student dialogs are not correct, causing the dialogs to be displayed full screen when we want them to be centered over their parent screen.
    * There is just not much logic to how the CSS styles are arranged in the files and how the CSS classes are defined (mostly because I don't work much with CSS).

2. Switch OpenCV Imshow Window to Mirror View. Mirror view would make it easier to hold a QR code up to the camera. Without mirror view, you have to move your phone with the QR code in the opposite direction that you want it to move on the screen.

3. There's a glitch on the main screen. If the database file controls are open and a user clicks on the button to open the config file controls, both sets of controls are visible. We should only show one set of controls at a time. That means we should unmount one set of controls when the other set becomes active, or move the controls to a modal dialog box.



