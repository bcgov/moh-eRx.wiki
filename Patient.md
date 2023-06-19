# Patient Resource

This HL7 FHIR-compliant resource endpoint supports interactions for patient demographics and other administrative information about an individual receiving care or other health-related services.

The data in the Resource covers the "who" information about the patient: its attributes are focused on the demographic information necessary to support the administrative, financial and logistic procedures. A Patient record is generally created and maintained by each organization providing care for a patient. A patient receiving care at multiple organizations may therefore have their information present in multiple Patient Resources.

## Supported HL7-v2 Interactions

```javascript
"contentType": "x-application/hl7-v2+er7"
```

| PharmaNet Interaction | Version | Hl7-v2 Request | Required System Scope |
| --- | --- | --- | --- |
| Patient Identification Query | PNet-R70.5 | TID_00 | system/Patient.read |
| Patient Address Update | PNet-R70.5 | TPA_00 | system/Patient.write |
| Assign Personal Health Number | PNet-R70.5 | TPH_00 | system/Patient.write |
| Patient Medication Profile Information Update |PNet-R70.5 | TPI_00 | system/Patient.write |
| Patient Profile Mailing Request | PNet-R70.5 | TPM_00 | system/Patient.read |
| Patient Name Search | PNet-R70.5 | TPN_00| system/Patient.read |

## Example TPN Request

```bash
TBD...
```

## The REST HL7 FHIR DocumentReference request using HTTP POST
