# Candidate Version 1.9.0 - Auditing

## Summary of Changes

* [#162](https://github.com/OHSUCMP/coach/issues/162) build out a basic audit framework

## Testing Instructions

No particular testing notes.  Use of COACH under normal conditions is sufficient.

## Notes/Outcome

## Developer Notes

This version includes a new `audit` database table, which contains the following fields:
- `id` - an auto-incrementing integer primary key
- `patId` - the internal patient ID for the user that triggered the _event_.  foreign key reference to _patient.id_
- `level` - a severity indicator for this audit record.  possible values are `INFO`, `WARN`, and `ERROR`
- `event` - a short bit of text that describes what happened
- `details` - a potentially longer bit of text with details relating to the _event_
- `created` - a timestamp that relates when the _event_ occurred

Audit hooks have been established in all page views and functions that create or modify data, and in key places where errors are encountered.  An additional _GlobalExceptionHandler_ has been created that intercepts all exceptions blowing out from Controller functions.

Note that Mustache template errors are not presently trapped, as the Mustache template framework operates after control returns from Controller classes.  We would like to implement Mustache template error auditing, just not quite sure where or how to best manage that at the moment.  Note for future development efforts.

### Properties file changes:


