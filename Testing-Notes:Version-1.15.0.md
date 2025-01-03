# Version 1.15.0

## Summary of Changes
* [#223](https://github.com/OHSUCMP/coach/issues/223) auto-shutdown workspace - wipe existing jobs for session on login before creating new job
* [#232](https://github.com/OHSUCMP/coach/issues/232) fix edge-case EncounterMatcher bug
* [#233](https://github.com/OHSUCMP/coach/issues/233) upgrade dependencies to resolve identified vulnerabilities for MU
* [#235](https://github.com/OHSUCMP/coach/issues/235) miscellaneous fixes and debug logging for MU integration
* [#237](https://github.com/OHSUCMP/coach/issues/237) fix that silly issue with the "Enter more blood pressures" icon and label appearing multiple times on the home page
* [#243](https://github.com/OHSUCMP/coach/issues/243) fix CodeQL and update GitHub Actions

## Testing Instructions

### Sandbox 

### POC

## Developer Notes

### Spring Boot Upgrade
This version includes an update to Spring Boot Starter Parent, upgrading from 2.6.7 to 3.4.1.  Most everything seems to work just fine out of the box, but I did need to make some changes to imports that used to bring in `javax.persistence.*`, which has changed to `jakarta.persistence.*`.  Had to also adjust a `@ManyToMany` relationship on the _ValueSet_ entity, but I tested all that out after the update and it's working just fine.  Also updated Gson and MySQL dependencies as my IDE began to yell about those after the update, but they all seem to work great now too.  I also tested the ability to serve encrypted traffic via SSL/TLS, which worked great too.  All said and done, a relatively painless update as best I can tell.

### HAPI FHIR Upgrade
This version also includes an update to the HAPI FHIR libraries, upgrading from 6.2.5 to 7.6.1.  By all accounts, this does not appear to contain any breaking changes.

### SMART-on-FHIR JavaScript Libraries Upgrade
This version also includes an update to the SMART-on-FHIR JavaScript libraries from 2.4.0 to 2.5.4.  This included a breaking change in how the handshake is received and processed by _fhir-complete-handshake.mustache_, but has been resolved.

### CQF-Ruler Upgrade
This version includes updates that upgrade CQF Ruler from 0.5.0 to 0.13.0.  This includes the addition of a new _cqfruler-assets_ folder, which contains two _H2_ database subfolders, one for 0.5.0 and one for 0.13.0 (the versions of H2 databases used by these versions of CQF Ruler are incompatible).  Additionally, the _docker-compose.override.yml_ file now references CQF Ruler 0.13.0.

### Processing order of incoming BP Observations has changed
In `BaseVendorTransformer` the processing order of _Observation_ resources has been modified in _transformIncomingBloodPressureReadings_.  Previously, an _Observation_ was checked for _Codings_ in the following order:
1. Panel
1. Systolic
1. Diastolic
1. Protocol 

It was observed at MU that some _Observation_ resources that contained only systolic or diastolic readings _also contained_ a panel coding, causing those component _Observation_ resources to be erroneously treated as panels.  The order has been modified to resolve this by moving the _Panel_ check to after the _Diastolic_ check.  This is the new order:

1. Systolic
1. Diastolic
1. Panel
1. Protocol

### Properties File Changes

#### application.properties:

#### fhirconfig.properties:

#### fhirqueries.properties:

#### logback.xml:
