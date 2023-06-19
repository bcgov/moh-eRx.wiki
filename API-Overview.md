# PharmaNet API

The PharmaNet APIs are organized by HL7 FHIR Resource Type. Each HL7 FHIR Resource type has its own PharmaNet URI, or endpoint. The Resources support one or more transactions related to the resource type and authorized access is managed by OAuth2 scopes.

## Medication Resources

- [Medication](Medication) is a Medication product.
- [MedicationDispense](MedicationDispense) is a medication dispense event record.
- [MedicationRequest](MedicationRequest) is a prescription for a patient.
- [MedicationStatement](MedicationStatement) is medication dispense history for a patient.

## Additional PharmaNet Resources

In addition to the core Medication Resources, PharmaNet supports additional resources and the corresponding HL7-v2 interactions.

- [Consent](Consent) is a consent directive for managing the protected word.
- [Claim](Claim) is claims related messaging about a prescription or dispense.
- [Location](Location) is location of a healthcare facility.
- [Patient](Patient) is information about the patient, including patient identity and demographics.
- [Practitioner](Practitioner) is information about a healthcare practitioner (e.g. a pharmacist or doctor).

## Permissions

Each resource endpoint examines the HL7-v2 transaction type submitted and then applies a permissions check, examining the access token provided to ensure that the calling client application has obtained the correct permissions to allow the request to be processed. If it hasn't, an HTTP 4xx Error Code will be returned, without any HL7-v2 response payload. The permission scopes are based on SMART FHIR specifications.

## PharmaNet HL7-v2 Interactions

The PharmaNet system supports a large number of message-based services that are based on the HL7 2.x Standard and the Canadian Pharmacists Association's [Pharmacy Claim Standard](https://www.pharmacists.ca/products-services/pharmacy-claim-standard/). The PharmaNet R70.5 Release of PharmaNet adds HL7-v2 Interactions for electronic prescribing.

To cross-reference these HL7 version 2 interactions to the HL7 FHIR Resource URI, see [Pharmanet R70 Interactions](R70-Interactions).
