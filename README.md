# CHM 151 Student Calendar Tool

A study planner for CHM 151 (General Chemistry I), Spring 2027.

Students can:

- see every course due date in week, month or list view (Eastern time)
- block out study time and log the time they actually spent
- compare spent, planned and suggested hours for each assignment
- let "Plan this week for me" fill the gap up to the suggested time
- save a PDF of their plan to bring to each Performance Review Conference
- export due dates and study blocks to Google, Apple or Outlook calendar (.ics)
- save and restore a backup file
- read how to use it on the Instructions tab, which opens on a student's first visit

All of a student's plans stay in their own browser. Nothing is sent anywhere.

## Course data

Due dates are built into `index.html` (the `ITEMS` list), taken from the course's
Canvas assignments on Dec 28, 2026. Update that list when due dates change.

Suggested prep time by assignment type is set in `TYPES` in `index.html`.
