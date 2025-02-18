# Version 1.16.0

## Summary of Changes
* [#180](https://github.com/OHSUCMP/coach/issues/180) implement JWKS
* [#251](https://github.com/OHSUCMP/coach/issues/251) update COACH links to government web pages
* [#254](https://github.com/OHSUCMP/coach/issues/254) update to facilitate specifying multiple clinics and phone numbers in recommendations
* [#256](https://github.com/OHSUCMP/coach/issues/256) create framework to facilitate site-specific resources

## Testing Instructions

### Sandbox 

### POC

## Developer Notes

### Properties File Changes

#### application.properties:
- added additional documentation to _FHIR JWT Configurations for BACKEND Context_ section, instructing how to create a PKCS8 private key and X.509 certificate with public key, using OpenSSL.
- added new property `site-specific-resources.pdf-folder.path`

#### fhirconfig.properties:

#### fhirqueries.properties:

#### logback.xml:
