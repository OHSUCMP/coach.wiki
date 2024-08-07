# Version 1.14.0

## Summary of Changes

* [#214](https://github.com/OHSUCMP/coach/issues/214) implement end-of-study logic
* [#215](https://github.com/OHSUCMP/coach/issues/215) sort BP history page to read new to old
* [#217](https://github.com/OHSUCMP/coach/issues/217) OutOfMemoryError - backend sessions appear to not be expiring correctly (bug)
* [#220](https://github.com/OHSUCMP/coach/issues/220) add additional "iss" and "scope" configs for Cerner / MU

## Testing Instructions

### Sandbox 

### POC

## Developer Notes


### Properties file changes:

#### application.properties:

For issue 214 (end-of-study logic):
* Added `end-of-study.permit-continued-use`
* Added `end-of-study.control-message-html`
* Added `end-of-study.intervention-message-html`

For issue 220 (Cerner / MU integration):
* Renamed `smart.scope` to `smart.patient.scope`
* Renamed `smart.iss` to `smart.patient.iss`
* Added `smart.provider.scope` (by default, duplicate of `smart.patient.scope`)
* Added `smart.provider.iss` (by default, duplicate of `smart.patient.iss`)
* Renamed `smart.ehr.clientId` to `smart.provider.clientId`

 
