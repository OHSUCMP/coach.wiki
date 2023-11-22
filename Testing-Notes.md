# Candidate Version 1.4.0 - REDCap Integration, Resources Tab

### Summary of Changes
* Implements REDCap workflow for consent and randomization
* Adds a Resources tab for additional info to participants
* Implements a consistent ordering of all recommendations on the home page. Recommendations will appear in this order: Blood Pressure Warning,Potential Adverse Reaction Detection,Monitoring, Therapy - Medicines, Therapy - Lifestyle changes, Hypertension Diagnosis

### Sandbox Testing Instructions
* Move through the [consent workflow](https://user-images.githubusercontent.com/2576491/281543478-fd1f56c9-2a6d-4195-a139-6e5e66ab428e.png) in REDCap with some participants. Start by navigating to https://coach-sandbox.ohsu.edu/launch-patient and selecting a participant to authenticate as. If the participant has not been seen before, you should be directed to the Information Sheet in REDCap to begin consent. 
* Fill out the information sheet, and confirm that the patient has been created in REDCap. You can do this in two ways:
** Go to the REDCap logging page and look for the recently created record: https://octri.ohsu.edu/redcap/redcap_v13.10.4/Logging/index.php?pid=6270
** Move through the REDCap survey workflow creating a memorable first/last name you can search on in REDCap. These do not have to match the name of the patient in the sandbox, but it could be helpful for later testing.
* Move all the way through to randomization, and then manually randomize the participant in REDCap. Ensure that the participant can now access COACH.
* You might also try navigating back to COACH after the following scenarios: failing screening, choosing not to consent, not finishing a survey, withdrawing from the study.
* Review the resources tab for content
* Review the order of recommendations on the home page. Usually, not all will show at once since recommendations are based on the specific record.

### POC Testing Instructions
* Not released yet

### Prod Testing Instructions
* Not released yet
* REDCap will be disabled in prod until the trial begins, so testing is simply confirming that no consent process occurs when pulling up a new patient.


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