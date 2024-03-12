# Candidate Version 1.10.1 - Bug fixes

## Summary of Changes

* [#181](https://github.com/OHSUCMP/coach/issues/181) improve auditing around vitals writeback failures
* [#182](https://github.com/OHSUCMP/coach/issues/182) ensure that home setting extension gets added to observations before bundling
* [#185](https://github.com/OHSUCMP/coach/issues/185) add readingDate timestamp to BP and Pulse audit logs

## Testing Instructions

### Sandbox

Used the sandbox Patient "No Extensions". This test case has 12 readings with the configured "home panel" LOINC of 72076-3 and no extension element in any of the observations. COACH properly interprets these as Home BPs based on the LOINC and adds the extension before forwarding to CQF Ruler.  

### POC

## Developer Notes

 
