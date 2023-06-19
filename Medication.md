# Medication Resource

This resource endpoint follows HL7 FHIR version 4.0.1 specifications.

This resource is primarily used for the identification and definition of a medication for the purposes of prescribing, dispensing, and administering a medication as well as for making statements about medication use.

## Supported HL7-v2 Interactions

```javascript
"contentType": "x-application/hl7-v2+er7"
```

| PharmaNet Interaction | Version | Hl7-v2 Request | Required System Scope |
| --- | --- | --- | --- |
| Drug Monograph Information TDR.00.50 | PNet-R70.5 | TDR_00 | system/Medication.read, or user/Medication.read |
