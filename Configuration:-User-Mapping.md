The user mapping configuration defines how OAG tells the backend which the user is. There are currently three types of user mapping supported. The default one is the jwt-mapping which transports the user information in a signed jwt token. This has the advantage that the user information cannot be forged by anyone who does not have access to the key. With the `jwt-mapping`, the backend system must validate the token. The jwt-mapping recommended method.

If the backend does not validate the token, the `no-mapping can` be used, which does not add any user information to the request. This might be useful for a server that hosts only public static files like a SPA frontend and does not need any authentication.

If the backend does not support jwt based authentication, the `header-mapping` can be used, which transports the user information as plain HTTP headers. In that case, one must make sure that the backend can only be reached by the OAG because anyone could add the same header to the request who has access to the backend.

# JWT-Mapping

```yaml
securityProfiles:
  webapplication:
    userMapping:
      type: "jwt-mapping"
      settings:
        headerName: "Authorization"
        headerPrefix: "Bearer "
        audience: "<<route-url>>"
        issuer: "<<hostUri>>"
        tokenLifetimeSeconds: 30
        signatureImplementation: "stub"
        signatureSettings: {}
        mappings:
          provider:       <<login-provider>>
          email_verified: userModel:email_verified
          email:          userModel:email
          proxy:          "constant:OWASP Application Gateway"
```

### Settings

- `headerName`: Defines the header in which the jwt will be transported to the backend.
- `headerPrefix`: Prefix that is added before the jwt.
- `audience` Value of the audience claim of the jwt. Can be any string or "<<route-url>>" which will use the url of the route as audience value.
- `issuer`: Issuer value for all strings. The special value `<<hostUri>>` will use the URI of OAG as defined in the main configuration.
- `tokenLifetimeSeconds` Defines how long the jwt tokens are valid. The token are cached and used for multiple request to the backend.
- `signatureImplementation` Defines which implementation for the jwt signature provider is used. Currently the supported values are: `stub`.
- `signatureSettings` Settings for the jwt signature provider.
- `mappings` List of additional claims. Key is the name of the claim in the jwt token. See below:

### Mappings

The following claims are always added to the jwt token:

- `sub` Id of the user
- `aud` Audience value as defined in the settings above
- `iat`, `nbf` Time when the jwt token was issued by OAG
- `exp` Expiry time of the jwt token. (iat + tokenLifetime)
- `iss` Issuer value as defined in the settings above
- `jti` Random 64bit hex value as token identifier
- `provider` The name of the login provider that the user used as defined in the loginProviders settings.

Additional claims can be configured via the mapping settings. The following type of mappings are supported:

- `<<user-id>>` References the if of the user.
- `<<login-provider>>` Referenced the login provider of the user session.
- `constant:<value>` Adds a constant value to the jwt. e.g. `foo: constant:bar` adds a claim "foo" with value "bar" to the token.
- `userModel:<reference>` Add a value from the user model. e.g.: `email: userModel:email` adds a claim "email" with the email of the user

The above configuration would create a JWT token that looks like the following:

```
{
  "alg": "HS256"
}.{
  "sub": "0000000000000000000000",
  "aud": "https://backendurl.org",
  "proxy": "OWASP Application Gateway",
  "nbf": 1615794294,
  "email_verified": "true",
  "provider": "google",
  "iss": "http://localhost:8080",
  "exp": 1615794324,
  "iat": 1615794294,
  "jti": "d537dae82ef13f16",
  "email": "user@email.com"
}.[Signature]
```

## No-Mapping

If OAG should not attach any information about the user to the request the following setting can be used:

```yaml
securityProfiles:
  webapplication:    
    userMapping:
      type: "no-mapping"
      settings: {}
```

## Header-Mapping

If transporting the user information in a jwt token is not an option, the header-mapping can be used as an alternative.

> :warning: **Please be careful when using the header-mapping because it's less secure than the jwt-mapping.**

When the header mapping is used, the following two additional security measures are needed:
* Make sure the backend can only be reached by OAG through network configuration (Anyone can craft headers that look like this)
* Add a shared secret (api key) to the request and verify it's presence on the backend.

```yaml
securityProfiles:
  webapplication:
    userMapping:
      type: "header-mapping"
      settings:
        mappings:
          X-USER-PROVIDER: <<login-provider>>
          X-USER-ID: <<user-id>>
          Authorization: env:APIKEY
```