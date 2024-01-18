# Candidate Version 1.8.2 - Patch

## Summary of Changes

* [#157](https://github.com/OHSUCMP/coach/issues/157) REDCap AE Survey link errors

This version tries to address errors seen in production when attempting to get the AE urvey link from REDCap to display on the home page. Sometime, REDCap returns an error. This version logs the response body and moves the AE logic down so that the error doesn't prevent the home page from displaying.

