# Claim Resource

This HL7 FHIR-compliant resource endpoint providing a provider-issued list of professional services and products which have been provided, or are to be provided, to a patient which is sent to an insurer for reimbursement.

The Claim is used by providers and payors, insurers, to exchange the financial information, and supporting clinical information, regarding the provision of health care services with payors and for reporting to regulatory bodies and firms which provide data analytics. The primary uses of this resource is to support eClaims, the exchange of information relating to the proposed or actual provision of healthcare-related goods and services for patients to their benefit payors, insurers and national health programs, for treatment payment planning and reimbursement.

For PharmaNet, A dispense recording is done through a Claim.

## Supported HL7-v2 Interactions

```javascript
"contentType": "x-application/hl7-v2+er7"
```

| PharmaNet Request Interaction | Version(s) | Hl7-v2 Request | Required System Scope |
| ------ | ------ | ------ | ------ |
| Adjudicate a Dispense Claim | PNet-R70.5 | TACTDU_01_REQUEST | system/MedicationDispense.write |
| Adjudicate a Dispense Claim Reversal | PNet-R70.5 | TACTDU_11_REQUEST | system/MedicationDispense.write |
| Adjudicate a Dispense Claim TAC/TDU/TRP | PNet-R70.5 | TACTDUTRP_01_REQUEST | system/MedicationDispense.write |
| Adjudicate a Dispense Claim TAC/TDU/TRR | PNet-R70.5 | TACTDUTRR_01_REQUEST | system/MedicationDispense.write |
| Adjudicate a Dispense Claim TAC/TDU/TRS | PNet-R70.5 | TACTDUTRS_01_REQUEST | system/MedicationDispense.write |
| Accumulated Totals Request | PNet-R70.5 | TDT_30_REQUEST | system/Claim.read |
| Claim Details | PNet-R70.5 | TDT_31_REQUEST | system/Claim.read |
| Same-Day Reversals | PNet-R70.5 | TDT_32_REQUEST | system.Claim.read |
| Prior Days Reversals | PNet-R70.5 | TDT_33_REQUEST | system.Claim.read |

## Permissions

The resource endpoint examines the HL7-v2 transaction type submitted and then applies a permissions check, examining the access token provided to ensure that the calling client applications has obtained the correct permissions to allow the request to be processed. If not an HTTP 40x Error Code will be returned, without any HL7-v2 response payload. The permission scopes are based on SMART on FHIR specifications.

## Example TDT Message

### TDT_30_REQUEST-666784

- Transaction: TDT_30_REQUEST
- Source: PNET R70

```code
tbd
```
Comments:
   1. userID - must be replaced with the actual authenticated ID of an individual user

