# PharmaNet API

You can find general information about the API [here](). All requests to the PharmaNet API require authentication. 

New to the PharmaNet API? View our [Getting Started Guide]().

The PharmaNet APIs are organized by HL7 FHIR Resource Type. Each HL7 FHIR Resource type has its own PharmaNet URI, or endpoint. The Resources support one or more transactions related to the resource type and authorized access is managed by OAuth2 scopes.

## Medications Resources

- [Medication](Medication)
- [MedicationDispense](MedicationDispense)
- [MedicationRequest](MedicationRequest)
- [MedicationStatement](MedicationStatement)

## Additional PharmaNet Resources

In addition to the core Medication Resources, PharmaNet supports additional resources and the corresponding HL7-v2 interactions.

- [Consent](Consent)
- [Claim](Claim)
- [Location](Location)
- [Patient](Patient)
- [Practitioner](Practitioner)

## PharmaNet HL7-v2 Interactions

The PharmaNet system supports a large number of message-based services that are based upon the HL7 version 2.x Standard and the Canadian Pharmacist’s Association (CPhA) “Pharmacy Claim Standard”. The PharmaNet R70.1 Release of PharmaNet adds HL7-v2 Interactions for electronic prescribing. 


To cross-reference these HL7 version 2 interactions to the HL7 FHIR Resource URI, see the following:

- [Pharmanet R70 Interactions](R70-Interactions)
- [PharmaNet V3.1 Interactions](V3-Interactions)
