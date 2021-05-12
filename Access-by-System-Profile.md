The following table shows the OAuth2 scopes required for a system profile. If  the profile is not listed, that system is not able to access the transaction.


| Transaction | API Resource | Authorization Scopes Needed | Permitted System Profile(s) |
| ------ | ------ | ------ | ------ |
| TAC/TDU Adjudicate Claims and Drug Utilization Evaluation (DUE) Update |  [Claim](Claim) | system/Claims.write, system/Claims.read | MDS, Pharmacy |
| TCP Patient Protective Word Maintenance | system/Consent.write, system/Consent.read | MDS, Pharmacy |
| TDR Drug Monograph Information | system/Medication.read | COMPAP, EDAP, EMR, In-Patient, Pharmacy |
| TDT Daily Totals Inquiry/Adjudication Reconciliation | | MDS, Pharmacy |