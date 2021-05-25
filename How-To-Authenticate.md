Before any client application can call the PharmaNet APIs, it must acquire and authorization token. It obtains this by authenticating with the Pharmanet Identity and Access Management platform using OAuth 2.0 Client Credentials Grant with Signed JWTs. 

## Example Call using OAuth2 Client Credentials Grant
This cUrl example shows how you might authenticate and get an Access token for making calls to the Patient API:

```bash
curl --location --request POST 'https://example.org/auth/realms/v2_pos/protocol/openid-connect/token' \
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

The signed JWT should contain the following structure, and has been signed by the certificate (private key) issued. 

```json
{
    "sub": "your_client_id",
    "iss": "https://some-authserver.example/auth/realms/somerealmcode",
    "aud":  "pharmanet",
    "exp": "1621299999"
}
```

### Signing the JWT

Keycloak generates a Java-proprietary keystore file (JKS) which has the private key for signing.  Unless your client is using Java, you will need to convert this to a certificate format using keytool:

```bash
keytool -importkeystore -srckeystore <jks_file_name.jks> -destkeystore <pk12_file_name.p12> -srcstoretype JKS -deststoretype PKCS12 -deststorepass <password>
```

Once you have converted it to a p12 format, you can then use it to sign the generated JWT, as shown above, then send the signed JWT as Base64 encoded data in the client_assertion field, as the Curl example, above shows. 
