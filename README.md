# Student Grade Management System

A desktop app built with Python and Tkinter for entering student records, calculating final grades, viewing class statistics, and visualizing the grade distribution. Records can also be saved to and loaded from CSV files.

## Features
- **Student management:** Add students with a name, student ID, assignment grade, and exam grade. Delete a selected student from the list.
- **Input checking:** The app shows an error if any field is left blank when adding a student.
- **Grade calculation:** Final grade = 40% assignment grade + 60% exam grade, shown next to each student.
- **Class statistics:** Uses pandas to calculate the class average, highest grade, and lowest grade. Statistics update when a student is deleted.
- **Histogram:** A matplotlib chart showing how many students fall into each 10-point final grade range (0-9 through 90-100), displayed inside the app window.
- **Data storage:** Save all records to a CSV file and load them back later. Student IDs are read as text so leading zeros are kept.

## Technologies
Python, Tkinter, pandas, matplotlib

## How to Use
1. Enter a name, student ID, assignment grade, and exam grade, then click **Add Student**.
2. Click **Calculate Grades** to see each student's final grade and the class statistics.
3. Click **Show Histogram** to view the grade distribution.
4. Select a student and click **Delete Selected Student** to remove them.
5. Click **Save to CSV** to store your records, or **Load from CSV** to open a saved file.

## Possible Improvements
- Check that grades are numbers between 0 and 100 when a student is added
- Let users edit an existing student's record
- Allow adjustable grade weights instead of the fixed 40/60 split
