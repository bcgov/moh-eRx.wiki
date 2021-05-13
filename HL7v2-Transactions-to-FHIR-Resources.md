This table maps the HL7v2 PharmaNet Transactions to FHIR Resources

| HL7v2 Transactions | Description | API FHIR Resource Name | 
| --------- | ----------- | ------ |
| TAC-TDU | Dispense Claims | [Claim](Claim) |
| TAC-TDU-TRP | Dispense Claim with TRP | [Claim](Claim) |
| TAC-TDU-TRR | Adjudicated Dispense Claim with TRR | [Claim](Claim) |
| TAC-TDU-TRS | Adjudicate Dispense Claim with TRS | [Claim](Claim) |
| TCP | Patient Keyword Maintenance | [Consent](Consent) |
| TDR | Drug Monograph | [Medication](Medication) |
| TDT | Claim Details, Reversals and Totals | [Claim](Claim) |
| TDU | DUE Inquiry | [MedicationStatement](MedicationStatement) |
| TDU-TRP | DUE Inquiry TRP | [MedicationStatement](MedicationStatement) |
| TDU-TRR | DUE Inquiry TRR | [MedicationStatement](MedicationStatement) |
| TDU-TRS | DUE Inquiry TRS | [MedicationStatement](MedicationStatement) |
| TID | Patient Identification Request | [Patient](Patient) |
| TIL | Location Details | [Location](Location) |
| TIP | Prescriber Identification | [Practitioner](Practitioner) |
| TMU | Medication Update | [MedicationDispense](MedicationDispense) |
| TPA | Patient Address Update | [Patient](Patient) |
| TPH | Patient PHN Assignment | [Patient](Patient) |
| TPI | Patient Profile Updates | [MedicationStatement](MedicationStatement) |
| TPI | Dispense Cancellation | [MedicationDispense](MedicationDispense) |
| TPM | Profile Mailing Request | [MedicationStatement](MedicationStatement) |
| TPN | Patient Name Search | [Patient](Patient) |
| TRP | Patient Profile Requests | [MedicationStatement](MedicationStatement) |
| TRR | Patient Recent Meds Profile | [MedicationStatement](MedicationStatement) |
| TRS | Patient Medication Profile | [MedicationStatement](MedicationStatement) |
| TRX | Prescriptions | [MedicationRequest](MedicationRequest) |

## Mapping Challenges
As you can imagine mapping the concept of a Profile was challenging. We made the decision to map Adverse Reactions, DUE lookups, etc agains the patient's medication profile and mapped that to the FHIR Resource concept of MedicationStatement. While this does overload that resource scope, it simplifies the API structure by not introducing AdverseEvent resource and others.  


