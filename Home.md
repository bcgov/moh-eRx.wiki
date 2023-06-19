# About PharmaNet

Every prescription dispensed in community pharmacies in B.C. is entered into PharmaNet.

PharmaNet, administered by the [Ministry of Health](https://www2.gov.bc.ca/health), was developed in consultation with health professionals and the public to improve prescription safety and support prescription claim processing.

PharmaNet users include community pharmacies, hospital pharmacies, emergency departments, hospitals, community health practices, the College of Pharmacists of British Columbia, and the College of Physicians & Surgeons of British Columbia.

For more information about PharmaNet, see [PharmaNet](https://www2.gov.bc.ca/gov/content/health/health-drug-coverage/pharmacare-for-bc-residents/pharmanet).

## The PharmaNet API

The PharmaNet API is a secure, modern, RESTful interface that allows authenticated and authorized access to all interactions available with PharmaNet. With the appropriate application profile configured by the Ministry, your application can interact with PharmaNet, allowing it to perform tasks such as submitting prescriptions and PharmaCare claims electronically. This new capability removes the need for paper-based prescriptions.

The PharmaNet API does not use the HNSecure private network and its required HNClient application. It uses modern OAuth2 standards for secure, stateless, and scalable authentication and authorization. Each transaction requires a valid OAuth2 JSON Web Token, or JWT.

### Examples of applications that benefit from the use of this API

- Pharmacy Systems
- Clinical Pharmacy Systems
- Private and Community Practice EMR Systems

## Agreement and Conformance

To use the PharmaNet API, you must comply with the PharmaNet API Agreement. In addition, in order to access Production-level PharmaNet APIs, your application must pass [conformance](https://www2.gov.bc.ca/gov/content/health/practitioner-professional-resources/software/conformance-standards).
