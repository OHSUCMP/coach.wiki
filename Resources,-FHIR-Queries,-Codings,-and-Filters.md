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

## FHIR Queries

The FHIR Queries that drive the retrieval of these Resources are defined in [fhirqueries.properties](https://github.com/OHSUCMP/coach/blob/master/src/main/resources/fhirqueries.properties).

This file has ample documentation with respect to usage and any replacement tokens that may be employed in those queries.

The key here is that if your FHIR server requires certain parameters, or must not include certain parameters, or if you want to change the lookback period that drives how far back COACH will query for resources, or has any other special structural requirements, this is where those configurations are made.

## Codings

COACH makes use of a combination of standard, hardcoded LOINC codes, along with configurable codes 