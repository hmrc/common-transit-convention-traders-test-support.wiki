Learn about API features, enhancements, fixes, breaking changes, deprecations, and documentation changes.

## 15 November 2022
### Features

- If you already have an arrival ID, you can use the new [Inject a fake NCTS Phase 5 arrival message](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders-test-support/2.0#Inject%20a%20fake%20NCTS%20Phase%205%20arrival%20message) endpoint to inject the following:
  - a ‘Goods Release Notification’ E_GDS_REL (IE025) message to simulate receipt of a message from the customs office of destination to the authorised consignee confirming that the goods are released at the destination
  - an ‘Unloading Permission’ E_ULD_PER (IE043) message to simulate receipt of a message from the customs office of destination to the authorised consignee to allow the unloading at the authorised place
  - a ‘Rejection From Office of Destination’ E_DES_REJ (IE057) message to simulate receipt of a message from the customs office of destination to the authorised consignee confirming that an ‘Unloading Remarks’ E_ULD_REM (IE044) message has failed validation
  - a ‘Request On Non-Arrived Movement’ E_REQ_MOV (IE140) message to simulate receipt of a message from the customs office of destination to the authorised consignee confirming that it does not have sufficient information that would allow for the discharge of the transit procedure

## 29 September 2022
### Features

- [CTC Traders Test Support API v2.0](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders-test-support/2.0) is now available:
  - it replaces v1.0 of the API, which is no longer available
  - it acts as a stub for injecting messages as if they have come from the NCTS
- If you already have a departure movement ID, you can use the [Inject a fake NCTS Phase 5 departure message](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders-test-support/2.0#Inject%20a%20fake%20NCTS%20Phase%205%20departure%20message) endpoint to inject:
  - a ‘Positive Acknowledge’ E_POS_ACK (IE928) message to simulate receipt of a positive acknowledgement of a departure declaration message (HTTP status code 201)
  - an ‘MRN Allocated’ E_MRN_ALL (IE028) message to simulate receipt of a Movement Reference Number (HTTP status code 201)