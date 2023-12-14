# Candidate Version 1.6.0 - Clinician View

## Summary of Changes
* [#106](https://github.com/OHSUCMP/coach/issues/106) implement Clinician view

## Testing Instructions

### Sandbox 

[Launch the sandbox](https://coach-sandbox.ohsu.edu/launch-patient)

1. Clinician View : Launch _COACH Sandbox - EHR Launch_ via Meld Sandbox (https://meld.interop.community/COACHsandbox/apps) to launch COACH in the `CARE_TEAM` context, for a patient who has not yet consented through REDCap.  Test for each _RedcapDataAccessGroup_ value: `OHSU`, `MU`, `VUMC`.  (Note: the data access group value is set in _application.properties_ and will require an application restart between tests for different access groups)

### POC

### Prod

## Tester Issues Created

## Notes/Outcome

## Developer Notes

### Properties file changes:

