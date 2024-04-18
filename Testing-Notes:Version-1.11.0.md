# Candidate Version 1.11.0 - Enhancements/Bug Fixes

## Summary of Changes

* [#189](https://github.com/OHSUCMP/coach/issues/189) NPE on recommendation element "source"
* [#191](https://github.com/OHSUCMP/coach/issues/191) Consent workflow for VUMC participants
* [#192](https://github.com/OHSUCMP/coach/issues/192) OMRON synchronizing text update
* [#193](https://github.com/OHSUCMP/coach/issues/193) Clinician Banner when viewing an unenrolled patient
* [#187](https://github.com/OHSUCMP/coach/issues/187) Hypotension workflow changes
* [#198](https://github.com/OHSUCMP/coach/issues/198) Address feedback from testing/review

## Testing Instructions

#189 should be tested by VUMC by reverting their Plan Definition changes

#191 was tested locally

#192 can only fully be tested in prod by someone with OMRON access. The risk is low, so testing is probably unnecessary.

### Sandbox

#193
With REDCap integration OFF:
1. :white_check_mark: Go to Meld sandbox and choose the EHR launch. Select any patient. No banner should be shown, since "enrollment" doesn't matter when REDCap is disabled.

With REDCap integration ON and POINTED TO THE TEST PROJECT:
1. :white_check_mark: Go to Meld sandbox and choose the Patient launch. Choose a patient and fill out the information sheet and consent, then close the tab.
2. :white_check_mark: Go to Meld sandbox and choose the EHR launch. Choose the same patient. The banner should be shown, because enrollment is not complete. Close the tab.
3. :white_check_mark: Go to Meld sandbox and choose the Patient launch. Choose the same patient again and fill out all required surveys then close the tab. Log in to REDCap as an admin and randomize the patient to complete their enrollment.
4. :white_check_mark: Go to Meld sandbox and choose the EHR launch. Choose the same patient. The banner should no longer be shown with the patient fully enrolled.

#187

:white_check_mark: Walk through the cases in this [slideshow](https://github.com/OHSUCMP/coach/files/14981471/COACH_changes_20240412.pptx)

## Developer Notes

Tested on 4/15 (AEY) 


