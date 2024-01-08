# Candidate Version 1.8.0 - ServiceRequest Orders

## Summary of Changes

* [#54](https://github.com/OHSUCMP/coach/issues/54) Process the Clinician Order from Epic FHIR
* [#86](https://github.com/OHSUCMP/coach/issues/86) Language for preset goal
* [#148](https://github.com/OHSUCMP/coach/issues/148) Participant can't complete Beliefs survey if they click away

## Testing Instructions

### Sandbox 

### POC

### Prod

## Tester Issues Created

## Notes/Outcome

## Developer Notes

### Properties file changes:

#### application.properties:
```
fhir.vitals-writeback-strategy=PATIENT
```

- removed `fhir.observation.bp-write` property
- added `fhir.vitals-writeback-strategy` which conceptually replaces `fhir.observation.bp-write` as an indicator about not just _whether_ to write vitals back to a source FHIR server, but specifically _how_ to write them back.  instead of the value being a _boolean_, it is now a _FhirStrategy_ enum value, which can be `PATIENT`, `BACKEND`, or `DISABLED`.

#### fhirconfig.properties:
```
service-request-order.bp-goal.custom-codings=urn:oid:1.2.840.114350.1.13.135.3.7.2.696580|340941|COACH PATIENT REPORTED BLOOD PRESSURE
service-request-order.bp-goal.note.systolic-regex=Systolic: ([0-9]+)
service-request-order.bp-goal.note.diastolic-regex=Diastolic: ([0-9]+)
```

- `service-request-order.bp-goal.custom-codings` - this documents one or more custom codings that can be used to identify a "BP goal" _ServiceRequest_ resource
- `service-request-order.bp-goal.note.systolic-regex` - this is a regular expression match string which will be issued against a _ServiceRequest.note_ element, with precisely one grouping (denoted by parentheses) where the text within the group is the systolic value that can be parsed as an integer
- `service-request-order.bp-goal.note.diastolic-regex` - this is a regular expression match string which will be issued against a _ServiceRequest.note_ element, with precisely one grouping (denoted by parentheses) where the text within the group is the diastolic value that can be parsed as an integer

#### fhirqueries.properties:
```
Patient.Strategy=PATIENT
Encounter.Strategy=PATIENT
Observation.Category.Strategy=PATIENT
Observation.Code.Strategy=PATIENT
Condition.Strategy=PATIENT
Goal.Strategy=PATIENT
MedicationStatement.Strategy=DISABLED
MedicationRequest.Strategy=PATIENT
Medication.Strategy=PATIENT
Procedure.Strategy=PATIENT
ServiceRequest.Query=ServiceRequest?subject={subject}&category=4
ServiceRequest.Strategy=BACKEND
```

- added the above `Strategy` properties to denote which kind of strategy to use for issuing the specified queries, which relate to the _FhirStrategy_ enum.  valid options are `PATIENT`, `BACKEND`, or `DISABLED`
- also added `ServiceRequest.Query` to denote the query used to make _ServiceRequest_ queries
