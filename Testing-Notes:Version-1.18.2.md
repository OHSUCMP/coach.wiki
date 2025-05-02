# Version 1.18.2

## Summary of Changes
* [#263](https://github.com/OHSUCMP/coach/issues/263) Augment COACH to handle additional resources indicating alcohol use

resolve POC alcohol/tobacco issues

## Testing Instructions

### Sandbox 

### POC

## Developer Notes

Fixing this for OHSU required adding a few new configuration properties.

### Properties File Changes

#### application.properties:
- `drinking.include-lookback-in-query` - This property identifies whether or not the FHIR query that pulls alcohol _Observations_ should include a `date` parameter that looks back 5 years, similar to other _Observation_ queries;
  - The default value for this is `http://loinc.org|72166-2|Tobacco smoking status`
- `drinking.get-value-from-component` - This property identifies whether or not the number of drinks consumed is represented as a sub-element in the _component_ array
  - The default value for this is `true`
- `drinking.component-coding` - This property identifies the _coding_ associated with the value representing the number of drinks consumed in the _component_ array, if the value is represented in the component array (this element only needs to be populated if `drinking.get-value-from-component` is `true`)
  - The default value for this is `http://loinc.org|8663-7|Cigarettes smoked current (pack per day) - Reported`

#### fhirconfig.properties:

#### fhirqueries.properties:

#### logback.xml:
