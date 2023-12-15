# Version 1.4.2 - REDCap Integration, Resources Tab

## Summary of Changes
* Implements REDCap workflow for consent and randomization
* Adds a Resources tab for additional info to participants
* Implements a consistent ordering of all recommendations on the home page. Recommendations will appear in this order: Blood Pressure Warning,Potential Adverse Reaction Detection,Monitoring, Therapy - Medicines, Therapy - Lifestyle changes, Hypertension Diagnosis
* Implements an auto-timeout/logout function.  The default for this is 15 minutes.  After 14 minutes of inactivity, a modal dialog will appear on the screen informing the user of the impending timeout.  Clicking a button on that dialog closes it and resets the timer.
* Implements active-session checking when the COACH window/tab receives focus, added to ensure that the auto-timeout function only occurs if a session is active, and to prevent access to COACH pages in the browser's "back" history.  If the session is found to be invalid, the page is replaced with a new "Unauthorized" page.
* [#114](https://github.com/OHSUCMP/coach/issues/114) Fixes errors in recommendations when an Epic patient without Blood Pressure observations is loaded into COACH

## Testing Instructions

### Sandbox - Completed
* Move through the [consent workflow](https://user-images.githubusercontent.com/2576491/281543478-fd1f56c9-2a6d-4195-a139-6e5e66ab428e.png) in REDCap with some participants. Start by navigating to https://coach-sandbox.ohsu.edu/launch-patient and selecting a participant to authenticate as. If the participant has not been seen before, you should be directed to the Information Sheet in REDCap to begin consent. 
* Fill out the information sheet, and confirm that the patient has been created in REDCap. You can do this in two ways:
1. Go to the REDCap logging page and look for the recently created record: https://octri.ohsu.edu/redcap/redcap_v13.10.4/Logging/index.php?pid=6270
1. Move through the REDCap survey workflow creating a memorable first/last name you can search on in REDCap. These do not have to match the name of the patient in the sandbox, but it could be helpful for later testing.
* Move all the way through to randomization, and then manually randomize the participant in REDCap. Ensure that the participant can now access COACH.
* You might also try navigating back to COACH after the following scenarios: failing screening, choosing not to consent, not finishing a survey, withdrawing from the study.
* Review the resources tab for content
* Review the order of recommendations on the home page. Usually, not all will show at once since recommendations are based on the specific record.
* Session timeout: Log into COACH and move the mouse cursor off the COACH window.  Do not interact with the COACH window or tab at all for 14 minutes.  After 14 minutes, a modal dialog should appear.  Clicking the "Continue Session" button should hide the dialog and allow continued use of COACH.  Letting the timer count down to 0 should redirect you to an "inactivity-logout" page.
* Preventing access to COACH pages via browser's "Back" button: Clicking the browser's "back" button after logging out of COACH, or by your session being expired via the auto-timeout function, should only very briefly display some static elements of the previous page, and be replaced by the "unauthorized" page thereafter.

### POC - Completed
* View a patient that has no blood pressures within the last 2 years. If one can't be identified, test in production with the known patient (see below).

### Prod
* Deployed 12/12
* REDCap will be disabled in prod until the trial begins. Confirm that no consent process occurs when pulling up a new patient.
* [Additional testing containing PHI](https://ohsuitg-my.sharepoint.com/:w:/r/personal/dunnem_ohsu_edu/Documents/From_Box/COACH%20High%20Blood%20Pressure/Phase2COACH/COACH%20App%20Testing/1.4.0/Production%20Testing.docx?d=w38607b56e8a44e54aa843d0834c705f1&csf=1&web=1&e=xpT21H)

## Tester Issues Created

* [#113](https://github.com/OHSUCMP/coach/issues/113) - (RESOLVED in 1.4.0) Participants without information sheet get stuck
* [#120](https://github.com/OHSUCMP/coach/issues/120) - (RESOLVED in 1.4.1) Errors when expiring provision sessions through scheduled job
* [#114](https://github.com/OHSUCMP/coach/issues/114) - (RESOLVED in 1.4.2) Reopened this issue after sandbox testing. The bug only impacted Epic.

## Notes/Outcome

* Sandbox testing performed by Michelle, Amy, and others
* POC testing performed by Amy. Original target version was 1.4.0. Required patch releases 1.4.1 and 1.4.2.
* Test for 1.4.1: Developer testing: Enable REDCap and begin a provisional session. Check the logs after 1 hour to see if the session expires.
* Test for 1.4.2: Load patient Helena C DMICE. Ensure recommendations are correct and look at calls to CQFRuler to ensure a fake condition is in the prefetch.
* Prod testing performed by Amy.


