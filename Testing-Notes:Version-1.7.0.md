# Candidate Version 1.7.0 - Clinician View

## Summary of Changes

* [#138](https://github.com/OHSUCMP/coach/issues/138) Omron integration - synchronize action needs to occur synchronously in separate thread

## Testing Instructions

### Sandbox 

1. Omron synchronization test : synchronize test Omron data in POC to a user that doesn't have any Omron readings synchronized yet.  Control should return directly to COACH after clicking "Allow" on the "Check the permissions you wish to grant" Omron page, with no perceptible *significant* delay (should happen within a couple seconds or so, *not* tens of seconds or minutes).  The home page should display the text "Omron data is currently synchronizing.  Please wait..." under the graph where the Omron synchronize link was previously displayed.  Refreshing the page should eventually show the newly synchronized Omron vitals in the chart, with the aforementioned "Please wait" text replaced with a "Omron data last synchronized ..." text.  These vitals should also be available in Epic via the patient's appropriate flowsheets.

### POC

### Prod

## Tester Issues Created

## Notes/Outcome

## Developer Notes

### Properties file changes:

