# PharmaNet Private Practice Interactions for ePrescribing

| Domain | Interaction Message | Description | FHIR Resource |
| --- | --- | --- | --- |
| PharmaNet | TIL_00.50 | Location inquiry | [Location](Location) |
| PharmaNet | TIL_00.50_RESPONSE | Location inquiry response | [Location](Location) |
| PharmaNet | TRX_X0.X5 | Retrieve patient prescription record | [MedicationRequest](MedicationRequest) |
| PharmaNet | TRX_X0.X5_RESPONSE | Retrieve patient prescription record response | [MedicationRequest](MedicationRequest) |
| PharmaNet | TRX_X4.X9 | Retrieve prescriber prescription record | [MedicationRequest](MedicationRequest) |
| PharmaNet | TRX_X4.X9_RESPONSE | Retrieve prescriber prescription record response | [MedicationRequest](MedicationRequest) |
| PharmaNet | TRXTRP_X0.X5 | Retrieve patient prescription and medication profile record | [MedicationRequest](MedicationRequest) |
| PharmaNet | TRXTRP_X0.X5_RESPONSE | Retrieve patient prescription and medication profile record response | [MedicationRequest](MedicationRequest) |
| PharmaNet | TRP_00.50 | Patient profile information (complete) | [MedicationStatement](MedicationStatement) |
| PharmaNet | TRP_00.50_RESPONSE | Patient profile information (complete) response | [MedicationStatement](MedicationStatement) |
| PharmaNet | TRR_00.50 | Patient profile information (latest) | [MedicationStatement](MedicationStatement) |
| PharmaNet | TRR_00.50_RESPONSE | Patient profile information (latest) response | [MedicationStatement](MedicationStatement) |
| PharmaNet | TDR_00.50 | Drug information and monograph | [Medication](Medication) |
| PharmaNet | TDR_00.50_RESPONSE | Drug information and monograph response | [Medication](Medication) |
| PharmaNet | TPM_00.50 | Patient profile mailing request | [MedicationStatement](MedicationStatement) |
| PharmaNet | TPM_00.50_RESPONSE | Patient profile mailing request response | [MedicationStatement](MedicationStatement) |
| PharmaNet | TDU_00.50 | Drug utilization evaluation (DUE) information inquiry | [Medication](Medication) |
| PharmaNet | TDU_00.50_RESPONSE | Drug utilization evaluation (DUE) information inquiry response | [Medication](Medication) |
| PharmaNet | TDUTRP_00.50 | DUE inquiry with patient profile information (complete) | [MedicationStatement](MedicationStatement) |
| PharmaNet | TDUTRP_00.50_RESPONSE | DUE inquiry with patient profile information (complete) response | [MedicationStatement](MedicationStatement) |
| PharmaNet | TDUTRR_00.50 | DUE inquiry with patient profile information (latest) | [MedicationStatement](MedicationStatement) |
| PharmaNet | TDUTRR_00.50_RESPONSE | DUE inquiry with patient profile information (latest) response | [MedicationStatement](MedicationStatement) |
| PharmaNet | TRX_X1.X6 | Record prescription | [MedicationRequest](MedicationRequest) |
| PharmaNet | TRX_X1.X6_RESPONSE | Record prescription response | [MedicationRequest](MedicationRequest) |
| PharmaNet | TRX_X2.X7 | Change prescription status | [MedicationRequest](MedicationRequest) |
| PharmaNet | TRX_X2.X7_RESPONSE | Change prescription status response | [MedicationRequest](MedicationRequest) |
| PharmaNet | TMU_01.51 | Update medication | [MedicationDispense](MedicationDispense) |
| PharmaNet | TMU_01.51_RESPONSE | Update medication response | [MedicationDispense](MedicationDispense) |
| PharmaNet | TMU_11.61 | Update medication reversal | [MedicationDispense](MedicationDispense) |
| PharmaNet | TMU_11.61_RESPONSE | Update medication reversal response | [MedicationDispense](MedicationDispense) |
| PharmaNet | TPI_00.50 | Patient profile information update | [MedicationStatement](MedicationStatement) |
| PharmaNet | TPI_00.50_RESPONSE | Patient profile information update response | [MedicationStatement](MedicationStatement) |

## Additional Domains: HL7-v3 Interactions

The following interactions are also needed by the private practice (e.g. EMR) profile. These interactions are not included in this API set, and may require differing integration requirements including system authorizations.

| Domain | Interaction Message | Description | FHIR Resource |
| --- | --- | --- | --- |
| Healthcare Client Registry | HCIM_IN_FindCandidates | Find Candidates | Patient |
| Healthcare Client Registry | HCIM_IN_FindCandidatesResponse | Find Candidates Response | Patient |
| Healthcare Client Registry | HCIM_IN_GetDemographics | Get Client Demographics | Patient |
| Healthcare Client Registry | HCIM_IN_GetDemographicsResponse | Get Client Demographics Response | Patient |
| Healthcare Client Registry | HCIM_IN_PersonRevised | Revise Person | Patient |
| Healthcare Client Registry | HCIM_IN_PersonRevisedResult | Revise Person Result | Patient |
| Provider Location Registry | PRPM_IN306010 | Provider Details Query | Practitioner |
| Provider Location Registry | PRPM_IN306011UV01 | Provider Details Query Response | Practitioner |
| Provider Location Registry | PRPM_IN303010 | Update Provider Request | Practitioner |
| Provider Location Registry | PRPM_IN303011 | Provider update response | Practitioner |
