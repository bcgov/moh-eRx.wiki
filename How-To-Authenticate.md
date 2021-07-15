Before any client application can call the PharmaNet APIs, it must acquire and authorization token. It obtains this by authenticating with the Pharmanet Identity and Access Management platform using OAuth 2.0 Client Credentials Grant with Signed JWTs. 

## Example Call using OAuth2 Client Credentials Grant
This cUrl example shows how you might authenticate and get an Access token used for making API calls, in this case specifically for Patient API calls:

```bash
curl --location --request POST 'https://keycloak.hlth.gov.bc.ca/auth/realms/v2_pos/protocol/openid-connect/token' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--data-urlencode 'grant_type=client_credentials' \
--data-urlencode 'client_id=your-client-id-goes-here' \
--data-urlencode 'audience=pharmanet' \
--data-urlencode 'scope=openid audience system/Patient.write system/Patient.read' \
--data-urlencode 'client_secret=your-client-secret-goes-here'
```

## Example Call with Signed JWT
The following is a cUrl call to get an access token. It takes as a parameter, among others, a signed JSon Web Token using a Web Signature. The signing is done using a private key that the client application context has access to. The IAM system knows the public key that is used to sign this Json Web Token. 

```bash
YOUR_CLIENT_ID=your_client_id
YOUR_CLIENT_SECRET=your_client_secret
YOUR_SIGNED_JWT={Base64-encoded signed JWT}

curl --request POST \
  --url 'https://IAM_DOMAIN/oauth/token' \
  --header 'content=type: application/x-www-form-urlencoded' \
  --data grant_type=client_credentials \
  --data client_id=YOUR_CLIENT_ID \
  --data client_secret=YOUR_CLIENT_SECRET \
  --data scope='openid audience system/MedicationRequest.write'
  --data client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer
  --data client_assertion={YOUR_SIGNED_JWT}


```


For the Signed JWT approach, it follows the standards of a JWT for OAuth 2.0 authentication which would look something like this:
```code
{
  "alg": "RS256",
  "typ": "JWT"
}
{
  "iss": "client-id-goes-here",
  "sub": "client-id-goes-here",
  "aud": "https://keycloak.hlth.gov.bc.ca/auth/realms/v2_pos/protocol/openid-connect/token",
  "jti": "553f06d8-2b13-456b-94ce-29fbf027e77e",
  "iat": 1626366948,
  "exp": 1626367848
}
```
The 'sub' and 'iss' are set to your client_id value. The 'aud' audience is set to the Keycloak Authorization Server's token endpoint.

A JWT assertion must contain the REQUIRED claims listed below.
| ----- | ----- |
| Claim | Description |
| iss |
[REQUIRED] Issuer. This must contain the client_id of the OAuth client. |
| sub |
[REQUIRED] Subject. This must contain the client_id of the OAuth client. |
| aud |
[REQUIRED] Audience. A value that identifies the authorization server as an intended audience. The authorization server must verify that it is an intended audience for the token. The audience should be the URL of the authorization server's token endpoint. |
| jti |
[REQUIRED] JWT ID. A unique identifier for the token, which can be used to prevent reuse of the token. These tokens must only be used once unless conditions for reuse were negotiated between the parties; any such negotiation is beyond the scope of this specification. |
| exp |
[REQUIRED] Expiration time on or after which the JWT must not be accepted for processing. |
| iat |
[OPTIONAL] Time at which the JWT was issued. |

### Example Curl request to authenticate using a Signed JSON Web Token (JWT):

```bash
curl --location --request POST 'https://keycloak.hlth.gov.bc.ca/auth/realms/v2_pos/protocol/openid-connect/token' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--data-urlencode 'client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer' \
--data-urlencode 'grant_type=client_credentials' \
--data-urlencode 'scope=openid system/MedicationRequest.write' \
--data-urlencode 'client_assertion=eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJwbmV0LWNsaWVudCIsInN1YiI6InBuZXQtY2xpZW50IiwiYXVkIjoiaHR0cHM6Ly9kZXYub2lkYy5nb3YuYmMuY2EvYXV0aC9yZWFsbXMvZmYwOXFuM2YvcHJvdG9jb2wvb3BlbmlkLWNvbm5lY3QvdG9rZW4iLCJqdGkiOiI1NTNmMDZkOC0yYjEzLTQ1NmItOTRjZS0yOWZiZjAyN2U3N2UiLCJpYXQiOjE2MjYzNjY5NDgsImV4cCI6MTYyNjM2Nzg0OH0.XL9OuYAy68GJ99a6xrOVaQzdMCqURQUOZZRdVh29UJukZz-RuNcF8EywfqLtnjG2HX5XJdDKsdywqVEKeH7ok47XT2lY246o95AJ2yIrDsSVJgwVbcsRs2w7tp58IC7nwJgfsTyqZfmi3BOzAW0uZRUViVgFoQuCR4OdRdD81_0wp3eOES56y8pmBepJeHN4YiRAEhEtHiBNxeeWRSbCYnMMVbFYWGn3EQ7ggU0RfGSnIUh61YY6j0V76HiZjgr6mR5-1ZhfgAYOMWyxdrhUZCLng0cgdDvvhyKkJ1Z2B3o0Nlppe1aQTjOaGuASoI9aLqet9IyIoSrY7qoJ8sxaUQ'
```

The client_assertion contains a standard Base64 Token of the signed JWT. You sign the JWT created using your private key and any of the following signing algorithms: RS256, RS384, or RS512. 

For details on how to Generate the Signed JWT and Make the OAuth 2.0 OIDC authentication call, see the example client, written in C# .NET 5 at: https://github.com/bcgov/moh-eRx/tree/dev/Client

### Example curl request to authenticate and get an Access Token for calling the APIs:

```bash
curl --location --request POST 'https://keycloak.hlth.gov.bc.ca/auth/realms/v2_pos/protocol/openid-connect/token' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--data-urlencode 'grant_type=client_credentials' \
--data-urlencode 'client_id=your-client-id-goes-here' \
--data-urlencode 'audience=pharmanet' \
--data-urlencode 'scope=openid audience system/Patient.write system/Patient.read' \
--data-urlencode 'client_secret=your-client-secret-goes-here'
```
For the above to work, you will need the URL of the token endpoint,  client_id and your client_secret.


