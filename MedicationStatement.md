# MedicationStatement Resource

This resource endpoint is following  HL7 FHIR version 4.0.1 specifications. It is a record of medication being taken by a patient, or that the medication has been given to a patient where the record is the result of a report from the patient, or another clinician. A medication statement is not a part of the prescribe->dispense->administer sequence but is a report that such a sequence (or at least a part of it) did take place resulting in a belief that the patient has received a particular medication.

## Supported HL7-v2 Interactions

The payload of a MedicationStatement request contains an HL7 FHIR compliant DocumentReference, which contains the HL7-v2 message, Base 64 encoded, as listed in the table below. A successful response will contain the corresponding HL7-v2 message, also wrapped in an HL7 FHIR DocumentReference.  



### DocumentReference attachment Content-Type

The HL7-v2 is base-64 encoded and must declare the following content-type:

```javascript
"contentType": "x-application/hl7-v2+er7"
```
| PharmaNet Interaction | Version | Hl7-v2 Request | Required System Scope |
| ------ | ------ | ------ | ----- |
| Patient Medication Profile Request | PNet-R70.5 | TRP_00_REQUEST| system/MedicationStatement.read |
| Patient Medication Profile Most Recent Only | PNet-R70.5 | TRR_00_REQUEST| system/MedicationStatement.read |
| Patient Profile Filled Elsewhere | PNet-R70.5 | TRS_00_REQUEST| system/MedicationStatement.read |
| DUE Inquiry | PNet-R70.5 | TDU_00_REQUEST | system/MedicationStatement.read |
| DUE Inquiry with patient profile information (complete) | PNet-R70.5 | TDUTRP_00_REQUEST | system/MedicationStatement.read |
| DUE Inquiry with patient profile information (latest) | PNet-R70.5 | TDUTRR_00_REQUEST | system/MedicationStatement.read |
| DUE Inquiry request | PNet-R70.5 | TDU_00_REQUEST | system/MedicationStatement.read |

## Permissions

The resource endpoint examines the HL7-v2 transaction type submitted and then applies a permissions check, examining the access token provided to ensure that the calling client applications has obtained the correct permissions (scopes) to allow the request to be processed. If not an HTTP 40x Error Code will be returned, without any HL7-v2 response payload. The permission scopes are based on SMART on FHIR specifications.


## Example Request Message

```code
TBD
```
