# COACH Resources, FHIR Queries, Codings, and Filters

COACH queries for Resources from the source FHIR server using a combination of hardcoded and user-specified Codings, which are then filtered and otherwise processed into application model objects.

This document attempts to shed light on how all of that works.

## Resources

COACH requests the following Resources:
- Patient
- Encounter
- Observation
- Condition
- Goal
- MedicationRequest
- Medication
- Procedure
- ServiceRequest

## Patient
_Patient_ resource is read from the FHIR server with the ID associated with the provided authentication token, using the `Patient.Lookup` query by way of the `Patient.Strategy` strategy in _fhirqueries.properties_.  [Click here](https://github.com/OHSUCMP/coach/blob/master/src/main/resources/fhirqueries.properties#L20-L25) for details.

Defaults:
```
Patient.Lookup=Patient/{id}
Patient.Strategy=PATIENT
```

## Encounters
COACH uses _Encounter_ resources to help identify the context of associated Blood Pressure _Observation_ resources.

### Query
_Encounter_ resources are read from the FHIR server using the `Encounter.Query` query by way of the `Encounter.Strategy` strategy in _fhirqueries.properties_.  [Click here](https://github.com/OHSUCMP/coach/blob/master/src/main/resources/fhirqueries.properties#L26-L31) for details.

Defaults:
```
Encounter.Query=Encounter?subject={subject}
Encounter.Strategy=PATIENT
```

### Encounter Filter
Encounter resources must have a _status_ of `FINISHED`, `ARRIVED`, `TRIAGED`, or `INPROGRESS` in order to be considered.

### Post-Filter Processing
COACH is only intended to consider _Home_ and _Outpatient Ambulatory Office Visit_ Encounters, in order to help identify associated Blood Pressure Observations as being of one context or the other.  COACH is explicitly disinterested in inpatient-context Encounters.

This classification can be represented in different ways depending on site-specific implementation decisions.  As such, there is no clear-cut way to make this determination.  However, this determination can be reliably made based on the [_class_](http://hl7.org/fhir/R4/encounter-definitions.html#Encounter.class) and [_type_](http://hl7.org/fhir/R4/encounter-definitions.html#Encounter.type) elements of the _Encounter_ resource.

To facilitate this identification, COACH provides for the following configurable properties in _fhirconfig.properties_:
- `encounter.office.class.in.codings`
  - Specifies one or more serialized _class_ codings that, if matched, positively identifies an Office visit
  - Default: `http://terminology.hl7.org/CodeSystem/v3-ActCode|AMB`
- `encounter.office.class.not-in.codings`
  - Specifies one or more serialized _class_ codings that, if matched, **negates identification** as an Office visit
- `encounter.office.type.in.codings`
  - Specifies one or more serialized _type_ codings that, if matched, positively identifies an Office visit
- `encounter.office.type.not-in.codings`
  - Specifies one or more serialized _type_ codings that, if matched, **negates identification** as an Office visit
- `encounter.home.class.in.codings`
  - Specifies one or more serialized _class_ codings that, if matched, positively identifies a Home context
  - Default: `http://terminology.hl7.org/CodeSystem/v3-ActCode|HH`
- `encounter.home.class.not-in.codings`
  - Specifies one or more serialized _class_ codings that, if matched, **negates identification** as Home context
- `encounter.home.type.in.codings`
  - Specifies one or more serialized _type_ codings that, if matched, positively identifies a Home context
- `encounter.home.type.not-in.codings`
  - Specifies one or more serialized _type_ codings that, if matched, **negates identification** as Home context

These configurations are used by the COACH [_EncounterMatcher_](https://github.com/OHSUCMP/coach/blob/master/src/main/java/edu/ohsu/cmp/coach/fhir/EncounterMatcher.java) that then processes each _Encounter_ resource, identifying each as either a _Home_ or _Office_ context, in which case the _Encounter_ is kept.  Otherwise, it is discarded.

## Blood Pressure Observations


## Pulse Observations

## Protocol Observations

## Encounter-Diagnosis Conditions

## Problem-List Conditions

## Adverse Event Conditions

## Order Service Requests

## Goals

## Medications

## Other Supplemental Resources









## FHIR Queries

The FHIR Queries that drive the retrieval of these Resources are defined in [fhirqueries.properties](https://github.com/OHSUCMP/coach/blob/master/src/main/resources/fhirqueries.properties).

This file has ample documentation with respect to usage and any replacement tokens that may be employed in those queries.

The key here is that if your FHIR server requires certain parameters, or must not include certain parameters, or if you want to change the lookback period that drives how far back COACH will query for resources, or has any other special structural requirements, this is where those configurations are made.

## Codings

COACH makes use of a combination of standard, hardcoded LOINC codes, along with configurable codes defined in [fhirconfig.properties](https://github.com/OHSUCMP/coach/blob/master/src/main/resources/fhirconfig.properties).

This file has ample documentation with respect to configuration and usage.

Each Coding represented in in COACH must adhere to a specific format to be properly deserialized into its appropriate object form at runtime.  That format is: `system|code|display`.

Coding components may be blank; if they are, those components are ignored.  For example:
- `system` -> `Coding("system", null, null)`
- `system|code` -> `Coding("system", "code", null)`
- `system|code|display` -> `Coding("system", "code", "display")`
- `|code` -> `Coding(null, "code", null)`
- `|code|display` -> `Coding(null, "code", "display")`
- `system||display` -> `Coding("system", null, "display")`
- `||display` -> `Coding(null, null, "display")`

### Blood Pressure Codings
Hardcoded:
- `http://loinc.org|55284-4|Blood pressure systolic and diastolic`
- `http://loinc.org|8480-6|Systolic blood pressure`
- `http://loinc.org|8462-4|Diastolic blood pressure`

Configurable:
- `bp.home.codings`
  - asdf
- `bp.office.codings`
- `bp.panel.custom-codings`
- `bp.systolic.custom-codings`
- `bp.diastolic.custom-codings`

// todo: describe these more

### Pulse Codings
Hardcoded:
- `http://loinc.org|8867-4|Heart rate`

Configurable:
- `pulse.custom-codings`

### Protocol Coding
Hardcoded:
- `http://loinc.org|9855-8|Blood pressure special circumstances`

### BMI Coding
Hardcoded:
- `http://loinc.org|39156-5|Body mass index`

### Tobacco Use Coding
Hardcoded:
- `http://loinc.org|72166-2|Tobacco smoking status`

### Alcohol Consumption Coding
Hardcoded:
- `http://loinc.org|11287-0|Alcoholic drinks/drinking D Reported`

### Counseling Procedure Coding
Hardcoded:
- `http://snomed.info/sct|409063005|Counseling (procedure)`

