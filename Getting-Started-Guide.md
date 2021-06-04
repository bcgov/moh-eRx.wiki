# Overview

Welcome to the PharmaNet API. This is a brief overview of how to use this API.

## Basic Information about the API

The PharmaNet REST API includes all the interactions available with PharmaNet. With the appropriate application profile configured by the Ministry your application can interact with PharmaNet, including the ability to submit prescriptions electronically. This new capability removes the need for paper-based prescriptions.

The PharmaNet API does not use the HNSecure private network and its required HNClient appliance. It uses modern OAuth2 standards for secure, stateless and scalable authentication and authorization. Each transaction requires a valid OAuth2 JSON Web Token, or JWT.

### Examples of applications that benefit from the use of this API include:

- Pharmacy Systems
- Clinical Pharmacy Systems
- Private and Community Practice EMR Systems.

## How to Get Started

To start developing with the PharmaNet API, you will need to apply. 

## How to Authenticate

As stated, the PharmaNet API requires each application to authenticate with an OAuth2 standards compliant Identity Access Management service. At the outset, it supports the client credentials grant flow with signed JWT, which is essentially a system account. 


