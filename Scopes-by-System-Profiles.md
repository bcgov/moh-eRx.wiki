The following table shows the OAuth2 scopes required for a system profile. If  the profile is not listed, that system is not able to access the transaction.


| Authorization Scope | COMPAP | EDAP | EMR | HA-BPMH | HAP | HA-Viewer | In-Patient | MDS | Pharmacy |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ----- |
| system/[Claim](Claim).read | N | N | N | N | N | N | N | Y | Y |
| system/[Claim](Claim).write | N | N | N | N | N | N | N | Y | Y |
| system/[Consent](Consent).read | N | N | N | N | N | N | N | Y | Y |
| system/[Consent](Consent).write | N | N | N | N | N | N | N | Y | Y |