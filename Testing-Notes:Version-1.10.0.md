# Candidate Version 1.10.0 - Tying up loose ends

## Summary of Changes

* [#167](https://github.com/OHSUCMP/coach/issues/167) complete UI error reporting logic
* [#169](https://github.com/OHSUCMP/coach/issues/169) add favicon.ico
* [#170](https://github.com/OHSUCMP/coach/issues/170) resolve Chart.js vulnerability
* [#30](https://github.com/OHSUCMP/coach/issues/30) remove IE-specific code, we are not going to try to support it
* [#171](https://github.com/OHSUCMP/coach/issues/171) improve documentation in properties files

## Testing Instructions

### Sandbox 

### POC

## Developer Notes

This release includes significant documentation of properties files.  While crafting this documentation, certain discrepancies became apparent, such as properties existing but never being used, or the naming of certain properties being inappropriate or otherwise confusing.  An effort has been made to resolve these discrepancies.

These are safe changes to make, but care should be taken to ensure that properties are updated accordingly.

### Properties file changes:

#### application.properties:

- Renamed `smart.patient.scope` to `smart.scope`, since scope is identical between _patient_ and _ehr_ contexts
- Removed `smart.ehr.scope` since it is now redundant to `smart.scope` and no longer used
- Renamed `smart.patient.redirectUri` to `smart.redirectUri`, since redirectUri is identical between _patient_ and _ehr_ contexts
- Removed `smart.ehr.redirectUri` since it is now redundant to `smart.redirectUri` and no longer used
- Renamed `smart.patient.iss` to `smart.iss` since iss is common and used for both _/launch-patient_ and _/launch-ehr_ endpoints
- Renamed `feature.button.clear-supplemental-data.show` to `feature.clear-supplemental-data.enabled`

#### fhirconfig.properties:

- Renamed `service-request-order.bp-goal.custom-codings` to `service-request-order.bp-goal.codings` because the _custom-_ prefix is used by convention to indicate that there are hard-coded codings that will always be used, and these _custom_ ones are used _in addition to_ those hard-coded ones.  That is not the case here; these codings **must** be specified.

#### fhirqueries.properties:

- Removed `Observation.Category.Query` - it is never used
- Removed `Observation.Category.Strategy` - it is never used
- Renamed `Observation.Code.Query` to `Observation.Query` as specifying `Code` is superfluous and unnecessary now that the `Category` form no longer exists
- Renamed `Observation.Code.Strategy` to `Observation.Strategy` as specifying `Code` is superfluous and unnecessary now that the `Category` form no longer exists
 
