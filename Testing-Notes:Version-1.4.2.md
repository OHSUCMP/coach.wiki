# 1.4.1 - PATCH: No Conditions Bugfix

## Summary of Changes
* [#114](https://github.com/OHSUCMP/coach/issues/114) Fixes a bug encountered only in Epic when a patient has no conditions.

## Testing Instructions

### Sandbox
* None

### POC
* Developer testing: Load patient Helena C DMICE. Ensure recommendations are correct and look at calls to CQFRuler to ensure a fake condition is in the prefetch.

### Prod
* None

## Notes/Outcome

* Tested by Amy in POC

