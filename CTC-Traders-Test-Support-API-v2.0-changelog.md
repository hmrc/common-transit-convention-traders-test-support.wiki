Learn about API features, enhancements, fixes, breaking changes, deprecations, and documentation changes.

## 29 September 2022
### Features

- [CTC Traders Test Support API v2.0](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders-test-support/2.0) is now available:
  - it replaces v1.0 of the API, which is no longer available
  - it acts as a stub for injecting messages as if they have come from the NCTS
- If you already have a departure movement ID, you can use the [Inject a fake NCTS Phase 5 departure message](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders-test-support/2.0#Inject%20a%20fake%20NCTS%20departure%20message) endpoint to inject:
  - a ‘Positive Acknowledge’ E_POS_ACK (IE928) message to simulate receipt of a positive acknowledgement of a departure declaration message (HTTP status code 201)
  - an ‘MRN Allocated’ E_MRN_ALL (IE028) message to simulate receipt of a Movement Reference Number (HTTP status code 201)