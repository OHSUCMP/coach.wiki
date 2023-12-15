# Version 1.5.0 - View for Control Group, Care Team Messages, FAQ

## Summary of Changes
* [#116](https://github.com/OHSUCMP/coach/issues/116) Handles REDCap Downtime with a message to Participant
* [#45](https://github.com/OHSUCMP/coach/issues/45) Adds FAQ page to Resources
* [#74](https://github.com/OHSUCMP/coach/issues/74) Care Team messages rewrite
* [#125](https://github.com/OHSUCMP/coach/issues/125) Add project version to footer
* [#64](https://github.com/OHSUCMP/coach/issues/64) Home page for Control group

## Testing Instructions

### Sandbox 

[Launch the sandbox](https://coach-sandbox.ohsu.edu/launch-patient)

1. Review FAQ page - some adjustments were made to the doc provided, so someone should review thoroughly
2. Pull up patient "Untreated Adverse Events". Click on each of the 2 "Contact your Care Team" links in their recommendations to review the text and flow for submitting information to the care team. One is due to side effects and the other due to ongoing high blood pressure.
3. Review patient "Olivia S" when REDCap is enabled. This patient is randomized as "Usual Care" and should see the basic view.

### POC - Released 12/15

1. Pull up COACH in Epic POC for Rose, Pink FHIR.
2. Click on the "Contact your Care Team" link on the home page. Review the page to confirm latest language, and click on Copy and Paste to ensure the language contains instructions for OHSU's instance of Epic.

### Prod

No testing required other than making sure it's up.

## Tester Issues Created

* [#127](https://github.com/OHSUCMP/coach/issues/127) RESOLVED Calculations in care team messages
* [#124](https://github.com/OHSUCMP/coach/issues/124) RESOLVED Fix popup instructions for sending a message to work with Cerner MyHealth
* [#134](https://github.com/OHSUCMP/coach/issues/134) RESOLVED Stoplight not showing in some cases

## Notes/Outcome

* Michelle and Amy tested the sandbox and issues were resolved and retested.

## Developer Notes

Properties file changes:
1. `contact.instructions-html` replaces `mychart.login.url` and `mychart.askAMedicalQuestion.url`
2. These two lines were added to the top of all properties files. They allow the release version to show up in the footer of the app:
```
app.name=@project.artifactId@
app.version=@project.version@

```
3. added property `cqfruler.cdshooks.basic-group.allow-filter.csv=plandefinition-HypertensiveEmergency,plandefinition-AdverseEvents`
