# Version 1.18.0

## Summary of Changes
* [#263](https://github.com/OHSUCMP/coach/issues/263) Augment COACH to handle additional resources indicating alcohol use
* [#274](https://github.com/OHSUCMP/coach/issues/274) MU tobacco use Observation resource not triggering recommendation due to missing "Packs/Day" unit of measurement
* [#277](https://github.com/OHSUCMP/coach/issues/277) augment site-specific resources logic to incorporate randomization group into path

## Testing Instructions

### Sandbox 

### POC

## Developer Notes
- Site-specific PDF logic now **requires** categorizing assets for each randomization group (_control_, _intervention_), and will incorporate a user's _RandomizationGroup_ (`BASIC`, `ENHANCED`) when deciding which assets to present to the user at runtime (`BASIC` maps to _control_, and `ENHANCED` maps to _intervention_).  

### Properties File Changes

#### application.properties:

#### fhirconfig.properties:
- `smoking.codings` - this property contains one or more _codings_ that COACH will use to query the FHIR server for smoking/tobacco-use resources.
  - The default value for this is `http://loinc.org|72166-2|Tobacco smoking status`.
- `smoking.get-value-from-component` - this property indicates whether or not the _valueQuantity_ element representing the number of packs-per-day of tobacco product the patient consumes is to be found in the _Observation.component_ array, or if it is to be found as a root element on the _Observation_ itself.
  - The default value for this is `true`.
- `smoking.component-coding` - this property contains a single coding that COACH will use to identify the _component_ array element that contains the sought-after _valueQuantity_ element representing the number of packs-per-day of tobacco product the patient consumes.  This property is required if `smoking.get-value-from-component` is `true`.  If `smoking.get-value-from-component` is `false`, this property will be ignored and may be left blank.
  - The default value for this is `http://loinc.org|8663-7|Cigarettes smoked current (pack per day) - Reported`.
- `drinking.codings` - this property contains one or more _codings_ that COACH will use to query the FHIR server for drinking/alcohol-use resources.
  - The default value for this is `http://loinc.org|11287-0|Alcoholic drinks per drinking day - Reported`

#### fhirqueries.properties:

#### logback.xml:
