# Current Candidate Version 1.4.0 - REDCap Integration, Resources Tab

### Summary of Changes
* Implements REDCap workflow for consent and randomization
* Adds a Resources tab for additional info to participants
* Implements a consistent ordering of all recommendations on the home page. Recommendations will appear in this order: Blood Pressure Warning,Potential Adverse Reaction Detection,Monitoring, Therapy - Medicines, Therapy - Lifestyle changes, Hypertension Diagnosis

### Sandbox Testing Instructions
* Move through the consent workflow in REDCap with some participants. Start by navigating to https://coach-sandbox.ohsu.edu/launch-patient and selecting a participant to authenticate as. If the participant has not been seen before, you should be directed to the Information Sheet in REDCap to begin consent. You should try to move all the way through to randomization and ensure that the participant can now access COACH. You should be able to find their record in REDCap to confirm they exist. They may be hard to identify by ID, so use a memorable first/last name (maybe matching the sandbox) when filling out forms.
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