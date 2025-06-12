# Version 1.19.0

## Summary of Changes
* [#286](https://github.com/OHSUCMP/coach/issues/286) add end-of-study logic to allow new users to skip REDCap logic
* [#287](https://github.com/OHSUCMP/coach/issues/287) fix smoking normalization to handle valueCodeableConcept for "never smoked tobacco"
* [#291](https://github.com/OHSUCMP/coach/issues/291) update caching logic to not throw RuntimeException if ForbiddenOperationException is caught

## Testing Instructions

### Sandbox 

### POC

## Developer Notes

- COACH can now run in a degraded state, if a user launches COACH with reduced permissions.  Previously, if a user launched COACH with reduced permissions, COACH would throw a _RuntimeException_ if an associated cache couldn't be populated, resulting in a generic error message displayed to the user, and preventing access to the application entirely.  Now, COACH will permit running without access to most resources (except only the _Patient_ resource, which is required), but any cache that cannot be populated due to insufficient permissions will generate an audit record in the COACH database.
- COACH has improved capabilities with respect to end-of-study logic, in order to permit non-study participants to use COACH at the same time that study-participants continue to participate in the study.  See below for configuration details.

### Properties File Changes

A new configuration property has been added to _application.properties_.

#### application.properties:
- `redcap.users-without-redcap-record-bypass-study.enabled` - associated with this release's [end-of-study patch](https://github.com/OHSUCMP/coach/issues/286), this property controls the ability for new COACH users to use COACH without participation in the study, while those presently enrolled in the study continue to participate.  If `true`, any user who comes into COACH who _does not have a REDCap record_ will be permitted to use COACH without restriction.  If `false`, _all users_ of COACH must first go through the REDCap consent and randomization process.

#### fhirconfig.properties:

#### fhirqueries.properties:

#### logback.xml:
