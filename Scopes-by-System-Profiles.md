The following table shows the OAuth2 scopes required for a system profile. The system should request the scopes they need for the specific transaction being called. All available scopes will not always be provided in the Access Token by default.

| Authorization Scope | COMPAP | EDAP | EMR | HA-BPMH | HAP | HA-Viewer | In-Patient | MDS | Pharmacy |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ----- |
| openid | M | M | M | M | M | M | M | M | M |
| system/[Claim](Claim).read | - | - | - | - | - | - | - | Yes | Yes |
| system/[Claim](Claim).write | - | - | - | - | - | - | - | Yes | Yes |
| system/[Consent](Consent).read | - | - | - | - | - | - | - | Yes | Yes |
| system/[Consent](Consent).write | - | - | - | - | - | - | - | Yes | Yes |
| system/[Location](Location).read | - | - | Yes | Yes | - | Yes | - | - | Yes |
| system/[Location](Location).write | - | - | - | - | - | - | - | - | - |
| system/[Medication](Medication).read | Yes | Yes | Yes | - | - | - | Yes | - | Yes |
| system/[Medication](Medication).write | - | - | - | - | - | - | - | - | - |
| system/[MedicationDispense](MedicationDispense).read | - | - | - | - | - | - | - | - | - |
| system/[MedicationDispense](MedicationDispense).write | Yes | Yes | Yes | Yes | - | - | - | Yes | Yes |
| system/[MedicationRequest](MedicationRequest).read | - | - | Yes | Yes | - | Yes | - | Yes | Yes |
| system/[MedicationRequest](MedicationRequest).write | - | - | Yes | Yes | - | - | - | Yes | Yes |
| system/[MedicationStatement](MedicationStatement).read | Yes | Yes | Yes | Yes | Yes | Yes | - | Yes | Yes |
| system/[MedicationStatement](MedicationStatement).write | Yes | Yes | Yes | Yes | - | - | Yes | Yes |Yes |
| system/[Patient](Patient).read | Yes | Yes | - | - | Yes | - | Yes | Yes | Yes |
| system/[Patient](Patient).write | Yes | Yes | - | - | - | - | Yes | Yes | Yes |
| system/[Practitioner](Practitioner).read | Yes | Yes | Yes | - | Yes | - | Yes | Yes | Yes |
| system/[Practitioner](Practitioner).write | - | - | - | - | - | - | - | - | - |