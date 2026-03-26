# MyApplication_EXP-5
Aim

To develop an Android application that demonstrates the use of a Toggle Button and displays a message indicating whether the button is ON or OFF.

Algorithm
1. Start Android Studio.
2. Create a new Android project.
3. Open the file activity_main.xml.
4. Design the layout using a RelativeLayout.
5. Add a ToggleButton to the layout.
6. Set properties like textOn as "ON" and textOff as "OFF".
7. Open MainActivity.java.
8. Import required classes such as ToggleButton, CompoundButton, and Toast.
9. Initialize the ToggleButton using findViewById().
10. Set an OnCheckedChangeListener to detect toggle state changes.
11. Check whether the button is ON or OFF using isChecked.
12. Display a message using Toast:
     If ON → "Toggle is ON"
     If OFF → "Toggle is OFF"
13. Run the application on an emulator or Android device.
14. Verify that the message changes when the toggle button is switched.
