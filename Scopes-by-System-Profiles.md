The following table shows the OAuth2 scopes required for a system profile. If  the profile is not listed, that system is not able to access the transaction.


| Authorization Scope | COMPAP | EDAP | EMR | HA-BPMH | HAP | HA-Viewer | In-Patient | MDS | Pharmacy |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ----- |
| openid | M | M | M | M | M | M | M | M | M |
| system/[Claim](Claim).read | - | - | - | - | - | - | - | Yes | Yes |
| system/[Claim](Claim).write | - | - | - | - | - | - | - | Yes | Yes |
| system/[Consent](Consent).read | - | - | - | - | - | - | - | Yes | Yes |
| system/[Consent](Consent).write | - | - | - | - | - | - | - | Yes | Yes |
| system/[Location](Location).read | - | - | Yes | Yes | - | Yes | - | - | Yes |
| system/[Location](Location).write | - | - | - | - | - | - | - | - | - |
| system/[Medication](Medication).read | - | - | - | - | - | - | - | - | - |
| system/[Medication](Medication).write | - | - | - | - | - | - | - | - | - |
| system/[MedicationDispense](MedicationDispense).read | - | - | - | - | - | - | - | - | - |
| system/[MedicationDispense](MedicationDispense).write | - | - | - | - | - | - | - | - | - |
| system/[MedicationRequest](MedicationRequest).read | - | - | - | - | - | - | - | - | - |
| system/[MedicationRequest](MedicationRequest).write | - | - | - | - | - | - | - | - | - |
| system/[MedicationStatement](MedicationStatement).read | - | - | - | - | - | - | - | - | - |
| system/[MedicationStatement](MedicationStatement).write | - | - | - | - | - | - | - | - | - |
| system/[Patient](Patient).read | - | - | - | - | - | - | - | - | - |
| system/[Patient](Patient).write | - | - | - | - | - | - | - | - | - |
| system/[Practitioner](Practitioner).read | - | - | - | - | - | - | - | - | - |
| system/[Practitioner](Practitioner).write | - | - | - | - | - | - | - | - | - |