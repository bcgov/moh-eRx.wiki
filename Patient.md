# Patient Resource

This HL7 FHIR-compliant resource endpoint for patient demographics and other administrative information about an individual receiving care or other health-related services.

The data in the Resource covers the "who" information about the patient: its attributes are focused on the demographic information necessary to support the administrative, financial and logistic procedures. A Patient record is generally created and maintained by each organization providing care for a patient. A patient receiving care at multiple organizations may therefore have its information present in multiple Patient Resources.

## Supported HL7-v2 Interactions

```javascript
"contentType": "x-application/hl7-v2+er7"
```
| PharmaNet Interaction |  Version  | Hl7-v2 Request | Required System Scope |
| ------ | ------ | ------ | ----- |
| Patient Identification Query TID.00.50 | PNet-R70.5 | TID_00 | system/Patient.read, or user/Patient.read |
| Patient Address Update TPA.00.50 | PNet-R70.5 | TPA_00 | system/Patient.write, or user/Patient.write |
| Assign Personal Health Number TPH.00.50 | PNet-R70.5 | TPH_00 | system/Patient.write, or user/Patient.write |
| Patient Profile Information Update TPI.00.50 |PNet-R70.5 | TPI_00 | system/Patient.write, or user/Patient.write |
| Patient Profile Mailing Request TPM.00.50 | PNet-R70.5 | TPM_00 | system/Patient.read, or user/Patient.read |
| Patient Name Search  TPN.00.50 | PNet-R70.5 | TPN_00| system/Patient.read, or user/Patient.read |

## Permissions

The resource endpoint examines the HL7-v2 transaction type submitted and then applies a permissions check, examining the access token provided to ensure that the calling client applications has obtained the correct permissions to allow the request to be processed. If not an HTTP 40x Error Code will be returned, without any HL7-v2 response payload. The permission scopes are based on SMART on FHIR specifications.

## Example TPN Request
```bash
TBD...
```

## The REST HL7 FHIR DocumentReference request using HTTP POST
