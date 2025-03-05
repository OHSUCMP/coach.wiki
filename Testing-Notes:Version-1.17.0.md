# Version 1.17.0

## Summary of Changes
* [#261](https://github.com/OHSUCMP/coach/issues/261) create framework option to writeback vitals one resource at a time for Oracle
* [#262](https://github.com/OHSUCMP/coach/issues/262) vitals writeback fixes for MU integration

## Testing Instructions

### Sandbox 

### POC

## Developer Notes
- created new `OracleVendorTransformer` class to handle specialness associated with sending resources back to Oracle
- JWKS endpoint has changed; it now conforms to established convention, available at _/.well-known/jwks.json_.

### Properties File Changes

#### application.properties:
- renamed property `fhir.security.jwt.client-id` to `smart.backend.clientId`
- added property `smart.backend.iss`
- added property `smart.backend.scope`
- renamed property `fhir.security.jwt.x509-certificate-file` to `smart.backend.jwt.x509-certificate-file`
- renamed property `fhir.security.jwt.pkcs8-private-key-file` to `smart.backend.jwt.pkcs8-private-key-file`
- added property `smart.backend.basic-auth.secret`

#### fhirconfig.properties:

#### fhirqueries.properties:

#### logback.xml:
