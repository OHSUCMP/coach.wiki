# Version 1.17.1

## Summary of Changes
* [#266](https://github.com/OHSUCMP/coach/issues/266) update BP source logic to consider component codings if panel and no top-level codings match
* [#267](https://github.com/OHSUCMP/coach/issues/267) fix /side-effects link
* [#268](https://github.com/OHSUCMP/coach/issues/268) add "active" flag to clinic_contact table
* [#274](https://github.com/OHSUCMP/coach/issues/274) MU tobacco use Observation resource not triggering recommendation due to missing "Packs/Day" unit of measurement

## Testing Instructions

### Sandbox 

### POC

## Developer Notes

### Properties File Changes

#### application.properties:

#### fhirconfig.properties:
- `smoking.codings` - this property contains one or more _codings_ that COACH will use to query the FHIR server for smoking/tobacco-use resources.
  - The default value for this is `http://loinc.org|72166-2|Tobacco smoking status`.
- `smoking.get-value-from-component` - this property indicates whether or not the _valueQuantity_ element representing the number of packs-per-day of tobacco product the patient consumes is to be found in the _Observation.component_ array, or if it is to be found as a root element on the _Observation_ itself.
  - The default value for this is `true`.
- `smoking.component-coding` - this property contains a single coding that COACH will use to identify the _component_ array element that contains the sought-after _valueQuantity_ element representing the number of packs-per-day of tobacco product the patient consumes.  This property is required if `smoking.get-value-from-component` is `true`.  If `smoking.get-value-from-component` is `false`, this property will be ignored and may be left blank.
  - The default value for this is `http://loinc.org|8663-7|Cigarettes smoked current (pack per day) - Reported`.

#### fhirqueries.properties:

#### logback.xml:
