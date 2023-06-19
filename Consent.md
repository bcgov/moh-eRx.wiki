# Consent Resource

This HL7 FHIR-compliant resource endpoint providing details and position information for consent where services are provided and resources and participants may be stored, found, contained, or accommodated.

In PharmaNet, a patient can protect their medication profile using a protective keyword. Only specific system profiles are able to manage that protective keyword for the patient. This is logically a mechanism supporting consent to access, which is why the keyword maintenance capability is part of the Consent resource.

## Supported HL7-v2 Interactions

```javascript
"contentType": "x-application/hl7-v2+er7"
```

| PharmaNet Interaction | Version | Hl7-v2 Request | Required System Scope |
| --- | --- | --- | --- |
| Patient Keyword Maintenance TCP.00.50 | PNet-R70.5 | TCP-00_REQUEST | system/Consent.write |

## Example TCP.00.50 Request

TBD

## The REST HL7 FHIR DocumentReference request using HTTP POST

TBD
