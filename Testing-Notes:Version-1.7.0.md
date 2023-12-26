# Candidate Version 1.7.0 - Omron sync performance, SSL

## Summary of Changes

* [#138](https://github.com/OHSUCMP/coach/issues/138) Omron integration - synchronize action needs to occur synchronously in separate thread
* [#140](https://github.com/OHSUCMP/coach/issues/140) establish mechanism to embed SSL certificate within COACH, so COACH can run with SSL without need for intermediate proxy
* [#80](https://github.com/OHSUCMP/coach/issues/80) implement BP entry range validation
* [#36](https://github.com/OHSUCMP/coach/issues/36) implement BP goal range validation
* [#151](https://github.com/OHSUCMP/coach/issues/151) Omron integration - only sync data up to 30 days before randomization date.
* [#67](https://github.com/OHSUCMP/coach/issues/67) Add tooltips to stoplight graphic
* [#141](https://github.com/OHSUCMP/coach/issues/141) Update protocol and language to specify 5 minutes between measurements
* [#142](https://github.com/OHSUCMP/coach/issues/142) Fix display on iPad mini screen size

## Testing Instructions

### Sandbox 

1. Omron synchronization test : synchronize test Omron data in POC to a user that doesn't have any Omron readings synchronized yet.  Control should return directly to COACH after clicking "Allow" on the "Check the permissions you wish to grant" Omron page, with no perceptible *significant* delay (should happen within a couple seconds or so, *not* tens of seconds or minutes).  The home page should display the text "Omron data is currently synchronizing.  Please wait..." under the graph where the Omron synchronize link was previously displayed.  Refreshing the page should eventually show the newly synchronized Omron vitals in the chart, with the aforementioned "Please wait" text replaced with a "Omron data last synchronized ..." text.  These vitals should also be available in Epic via the patient's appropriate flowsheets.
2. BP range validation: Go to the _Home BP Entry_ screen and attempt to enter systolic and diastolic values that are out of range.  Systolic must be between 50 and 300, while Diastolic must be between 30 and 200.
3. BP goal range validation : go to the _Goals_ screen and attempt to enter blank, or out of range systolic and / or diastolic values.  Systolic goal must be between 120 and 150.  Diastolic goal must be between 80 and 90.  Entering any values outside of these ranges should outline the offending input in red and display an appropriate context message.
4. On the home page, scroll over the stoplight graphic and review the tooltip. You need an enhanced patient. Try Kyle J.
5. Review the protocol and language on the BP entry page for additions referring to 5 minute wait between measurements
6. Open a patient in your browser, and check the usability of the home page at different sizes using the developer tools. [Here](https://docs.inductiveautomation.com/display/DOC80/Test+Your+Responsive+Design+Using+Chrome%27s+Developer+Tools) are instructions for doing this in Chrome.

### POC

### Prod
1. On initial Omron sync, readings should only be retrieved from the date starting at 30 days before the user's REDCap randomization date.

## Tester Issues Created

## Notes/Outcome

## Developer Notes
- SSL/TLS can be tested in this release by setting `server.ssl.enabled=true` in _application.properties_.  Ensure that `server.ssl.key-store` refers to a valid path.  Once enabled, COACH should only accept HTTPS requests.  (note: we don't need this at any of our OHSU instances since we have that proxy in place which handles it, but MU will need this)

### Properties file changes:

