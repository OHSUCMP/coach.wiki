# Version 1.3.3 - Low Blood Pressure Workflow

### Sandbox Testing Instructions
* On the BP entry page, enter a low blood pressure with a time of now. You should be redirected to home with a popup telling you why.
* Review the graph display when the most recent entry is a low blood pressure. Stop sign should show with low BP language.
* Review the recommendation to ensure it is correct.
* Enter a second low blood pressure with a time of now.
* After redirect, the Adverse Event recommendation should show.

### POC Testing Instructions
Repeat Sandbox testing.

### Prod Testing Instructions
This release cannot be tested in production unless a recent low BP is encountered for a patient.