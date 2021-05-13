# MedicationDispense Resource

This resource endpoint is following  HL7 FHIR version 4.0.1 specifications. Indicates that a medication product is to be or has been dispensed for a named person/patient. This includes a description of the medication product (supply) provided and the instructions for administering the medication. The medication dispense is the result of a pharmacy system responding to a medication order.

For PharmaNet, recording a dispense request is overloaded with the associated claim request. As a result, the interactions for inquiring about dispense claim totals, and such, are provided through the Claim resource. 

## Supported HL7-v2 Interactions

```javascript
"contentType": "x-application/hl7-v2+er7"
```

The payload of a MedicationDispense request contains an HL7 FHIR compliant DocumentReference, which contains the HL7-v2 message, Base 64 encoded, as listed in the table below. A successful response will contain the corresponding HL7-v2 message, also wrapped in an HL7 FHIR DocumentReference.  

| PharmaNet Interaction |  Version | Hl7-v2 Request | Required System Scope |
| ------ | ------ | ------ | ----- |
| Adjudicate a Dispense Claim | PNet-R70.5 | TACTDU_01_REQUEST | system/MedicationDispense.write |
| Adjudicate a Dispense Claim Reversal | PNet-R70.5 | TACTDU_11_REQUEST | system/MedicationDispense.write |
| Adjudicate a Dispense Claim TAC/TDU/TRP | PNet-R70.5 | TACTDUTRP_01_REQUEST | system/MedicationDispense.write |
| Adjudicate a Dispense Claim TAC/TDU/TRR | PNet-R70.5 | TACTDUTRR_01_REQUEST | system/MedicationDispense.write |
| Adjudicate a Dispense Claim TAC/TDU/TRS | PNet-R70.5 | TACTDUTRS_01_REQUEST | system/MedicationDispense.write |
| Medication Update | PNet-R70.5 | TMU_01_REQUEST | system/MedicationDispense.write |
| Medication Update Reversal  | PNet-R70.5 | TMU_11_REQUEST | system/MedicationDispense.write |

## Permissions

The resource endpoint examines the HL7-v2 transaction type submitted and then applies a permissions check, examining the access token provided to ensure that the calling client applications has obtained the correct permissions to allow the request to be processed. If not an HTTP 40x Error Code will be returned, without any HL7-v2 response payload. The permission scopes are based on SMART on FHIR specifications.



## Example Request Message

```code
TBD
```
