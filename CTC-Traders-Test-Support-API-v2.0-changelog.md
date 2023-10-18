Learn about API features, enhancements, fixes, breaking changes, deprecations, and documentation changes.

## 18 October 2023
### Announcement

- **CTC Traders Test Support API v2.0 has been withdrawn:**
    - please use NCTS5 Trader Test to test your software
    - for more information, see [CTC Traders API phase 5 testing guide](https://developer.service.hmrc.gov.uk/guides/ctc-traders-phase5-testing-guide/#trader-test)

## 19 January 2023
### Features

- If you already have an arrival ID, you can use the [Inject a fake NCTS Phase 5 arrival message](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders-test-support/2.0#Inject%20a%20fake%20NCTS%20Phase%205%20arrival%20message) endpoint to inject the following:
  - a ‘Discrepancies’ E_DIS_SND (IE019) message to simulate receipt of a message from the customs office of departure to the holder of the transit procedure at departure notifying the trader that major discrepancies have been reported in destination control results
  - a Write-Off Notification E_WRT_NOT (IE045) message to simulate receipt of a message from the customs office of departure to the holder of the transit procedure at departure - this message is sent in response to one of the following messages:
    - a ‘Goods Release Notification’ E_GDS_REL (IE025) message sent by the customs office of destination to the trader at destination confirming that a transit procedure has ended successfully
    - a ‘Recovery Notification’ E_REC_NOT (IE035) message sent by the competent authority of recovery at departure if the goods in a transit movement have not arrived within seven months of the arrival date or if the goods have been placed in recovery because of major discrepancies
  - a ‘Forwarded Incident Notification To ED’ E_INC_NOT (IE182) message to simulate receipt of a message from the customs office of departure to the holder of the transit procedure that provides information about incidents during the journey of a transit movement that require investigation by a customs officer to establish suspicion of fraud or some other irregularity and thus determine whether to recommend recovery

## 28 November 2022
### Features

- If you already have a departure movement ID, you can now use the [Inject a fake NCTS Phase 5 departure message](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-traders-test-support/2.0#Inject%20a%20fake%20NCTS%20Phase%205%20departure%20message) endpoint to inject:

  - an ‘Amendment Acceptance’ E_AMD_ACC (IE004) message to simulate receipt of a message from the customs office of departure to the holder of the transit procedure notifying the holder that a ‘Declaration Amendment’ E_DEC_AMD (IE013) message has passed validation
  - an ‘Invalidation Decision’ E_INV_DEC (IE009) message to simulate receipt of a message from the customs office of departure to the holder of the transit procedure notifying the holder about one of the following:
    - a ‘Declaration Invalidation Request’ E_DEC_INV (IE014) message (sent before release for transit) has been successful
    - a declaration has been cancelled after a ‘Release for Transit’ E_REL_TRA (IE029) message was sent to the holder
  - a ‘Release for Transit’ E_REL_TRA (IE029) message to simulate receipt of a message from the customs office of departure to the holder of the transit procedure notifying the holder that a movement has been released for transit - this message can be sent by the office after any of the following messages:
    - MRN Allocated’ E_MRN_ALL (IE028)
    - ‘Amendment Acceptance’ E_AMD_ACC (IE004)
    - ‘Control Decision Notification’ E_CTR_DEC (IE060)
  - a ‘Recovery Notification’ E_REC_NOT (IE035) message to simulate receipt of a message from the customs office of departure to the holder of the transit procedure to notify the holder that (whichever is applicable):
    - major discrepancies reported in a ‘Discrepancies’ E_DIS_SND (IE019) message have not been resolved
    - the recovery process has started for non-arrival of goods - the message is sent between a ‘Release for Transit’ E_REL_TRA (IE029) message and a ‘Write-off Notification’ E_WRT_NOT (IE045) message
    - the recovery process has started because of incidents during the journey of the transit movement - the message is sent between a ‘Forwarded Incident Notification To ED’ E_INC_NOT (IE182) message and a ‘Write-off Notification’ E_WRT_NOT (IE045) message
  - a ‘No Release for Transit’ E_REL_NOT (IE051) message to simulate receipt of a message from the customs office of departure to the holder of the transit procedure to notify the holder that a movement cannot be released for transit - the message is sent after any of the following messages:
    - ‘Guarantee Not Valid’ E_GUA_INV (IE055) is sent but a Declaration Amendment’ E_DEC_AMD (IE013) is not in reply within the allowed time period -  if the result of the guarantee check is not successful
    - ‘MRN Allocated’ E_MRN_ALL (IE028) but the transit declaration subsequently fails a risk assessment
    - ‘Control Decision Notification’ E_CTR_DEC (IE060) - if the control results of a movement are unsatisfactory
  - a ‘Guarantee Not Valid’ E_GUA_INV (IE055) message to simulate receipt of a message from the customs office of departure to the holder of the transit procedure to notify the holder that the declared guarantee of a movement is invalid
  - a ‘Rejection From Office Of Departure’ E_DEP_REJ (IE056) message to simulate receipt of a message from the customs office of departure to the holder of the transit procedure confirming that a ‘Declaration Data’ E_DEC_DAT (IE015) message has failed validation
  - a ‘Control Decision Notification’ E_CTR_DEC (IE060) message to simulate receipt of a message from the customs office of departure to the holder of the transit procedure notifying the holder about upcoming control activities - this message is sent in response to the ‘MRN Allocated’ E_MRN_ALL (IE028) message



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