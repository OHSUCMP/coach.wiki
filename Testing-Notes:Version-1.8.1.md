# Candidate Version 1.8.1 - Patch

## Summary of Changes

* [#156](https://github.com/OHSUCMP/coach/issues/156) Split writeback of pulse and BP

This version adds more flexible configuration of writeback, so that BP values can be written to the EHR, while Pulse values can be disabled. We are currently debugging issues with Epic writeback of pulse values, and did not want to delay launch of the clinical trial. This was tested directly in production as part of the final runthrough.

### Properties file changes:

#### application.properties:

Replaced 
```
fhir.vitals-writeback-strategy=
```

With separate config for BP and Pulse:

```
fhir.bp-writeback-strategy=
fhir.pulse-writeback-strategy=
```
