# Version 1.15.0

## Summary of Changes

* [#232](https://github.com/OHSUCMP/coach/issues/232) fix edge-case EncounterMatcher bug
* [#233](https://github.com/OHSUCMP/coach/issues/233) upgrade dependencies to resolve identified vulnerabilities for MU
* [#235](https://github.com/OHSUCMP/coach/issues/235) miscellaneous fixes and debug logging for MU integration


## Testing Instructions

### Sandbox 

### POC

## Developer Notes
This version includes an update to Spring Boot Starter Parent, upgrading from 2.6.7 to 3.4.0.  Most everything seems to work just fine out of the box, but I did need to make some changes to imports that used to bring in `javax.persistence.*`, which has changed to `jakarta.persistence.*`.  Had to also adjust a `@ManyToMany` relationship on the _ValueSet_ entity, but I tested all that out after the update and it's working just fine.  Also updated Gson and MySQL dependencies as my IDE began to yell about those after the update, but they all seem to work great now too.  I also tested the ability to serve encrypted traffic via SSL/TLS, which worked great too.  All said and done, a relatively painless update as best I can tell.

### Properties file changes:

#### application.properties:
