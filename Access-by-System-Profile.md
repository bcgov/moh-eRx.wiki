The following table shows the OAuth2 scopes required for a system profile. If  the profile is not listed, that system is not able to access the transaction.


| Transaction | API Resource | Authorization Scopes | Permitted System Profile(s) |
| ------ | ------ | ------ | ----------- |
| TAC/TDU Adjudicate Claims and Drug Utilization Evaluation (DUE) Update |  [MedicationDispense](MedicationDispense) | system/MedicationDispense.write, system/MedicationDispense.read | MDS, Pharmacy |
| TCP Patient Protective Word Maintenance | [Consent](Consent) | system/Consent.write, system/Consent.read | MDS, Pharmacy |
| TDR Drug Monograph Information | [Medication](Medication) | system/Medication.read | COMPAP, EDAP, EMR, In-Patient, Pharmacy |
| TDT Daily Totals Inquiry/Adjudication Reconciliation | [Claim](Claim) | system/Claim.read system/Claim.write | MDS, Pharmacy |
| TDU DUE Inquiry | [MedicationStatement](MedicationStatement) | system/MedicationStatement.read | COMPAP, EDAP, EMR, HA-BPMH, In-Patient, Pharmacy |
| TAC/TDU DUE Update & Reversal | [MedicationDispense](MedicationDispense) | system/MedicationDispense.write | MDS, Pharmacy |
| TID Patient Identification | [Patient](Patient) | system/Patient.read | COMPAP, EDAP, HAP, In-Patient, MDS, Pharmacy |
| TIL Get Location Details | [Location](Location) | system.Location.read | EMR, HA-BPMH, HA-Viewer, Pharmacy |
| TIP Prescriber Identification | [Practitioner](Practitioner) | system/Practitioner.read | COMPAP, EDAP, EMR, HAP, In-Patient, MDS, Pharmacy | TMU Medication Update & Update Reversal | [MedicationDispense](MedicationDispense) | system/MedicationDispense.write | COMPAP, EDAP, EMR, HA-BPMH, Pharmacy |
| TPA Patient Address Update | [Patient](Patient) | system/Patient.write system/Patient.read | COMPAP, EDAP, In-Patient, MDS, Pharmacy |
| TPH PHN Assignment | [Patient](Patient) | system/Patient.write system/Patient.read | COMPAP, EDAP, MDS, Pharmacy |
| TPI Patient Medication Profile Information Update | [MedicationStatement](MedicationStatement) | system/MedicationStatement.write | COMPAP, EDAP, EMR, HA-BPMH, In-Patient, MDS, Pharmacy |
| TPM Profile Mailing Request | [MedicationStatement](MedicationStatement) | system/MedicationStatement.read | COMPAP, EMR, Pharmacy |
| TPN Patient Name Search | [Patient](Patient) | system/Patient.read | COMPAP, EDAP, In-Patient, MDS, Pharmacy |
| TRP Patient Medication Profile Request | [MedicationStatement](MedicationStatement) | system/MedicationStatement.read | COMPAP, EDAP, EMR, HA-BPMH, HAP, HA-Viewer, In-Patient, MDS, Pharmacy |
| TRR Patient Medication Profile Request (Most Recent 15) | [MedicationStatement](MedicationStatement) | system/MedicationStatement.read | COMPAP, EDAP, EMR, HAP, In-Patient, MDS, Pharmacy |
| TRS Patient Medication Profile Request (Filled Elsewhere) | [MedicationStatement](MedicationStatement) | system/MedicationStatement.read | Pharmacy |
| TRX (X0/X5) Retrieve Patient Prescription | [MedicationRequest](MedicationRequest) | system/MedicationRequest.read | EMR, HA-BPMH, HA-Viewer, MDS, Pharmacy |
| TRX (X1/X6) Record a Prescription | [MedicationRequest](MedicationRequest) | system/MedicationRequest.write | EMR, HA-BPMH, MDS, Pharmacy |
| TRX (X2/X7) Update Prescription Status | [MedicationRequest](MedicationRequest) | system/MedicationRequest.write | EMR, HA-BPMH, MDS, Pharmacy |
| TRX (X3/X8) Adapt a Prescription | [MedicationRequest](MedicationRequest) | system/MedicationRequest.write | Pharmacy |
| TRX (X4/X9) Retrieve Prescriber Prescription |  [MedicationRequest](MedicationRequest) |  system/MedicationRequest.write | EMR, HA-BPMH, Pharmacy |

