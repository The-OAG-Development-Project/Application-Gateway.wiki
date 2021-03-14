The user mapping configuration defines how OAG tells the backend who the user is. There are currently three types of user mapping supported. The default one is the `jwt-mapping` which transports the user information in a signed jwt token. This has the advantage that the user information cannot be forged by anyone who does not have access to the key. With the jwt-mapping the backend system must validate the token. The jwt-mapping recommended method.


If the backend does not validate the token the `no-mapping` can be used which does not add any information about the user to the request. This might be useful for server that hosts only public static files like an SPA frontend.

If the backend does not support jwt based authentication the `header-mapping` can be used which transports the user information as plain http headers. In that case, one must make sure that the backend can only be reached by the OAG because anyone could add the same header to the request who has access to the backend.

# JWT-Mapping

```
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
```

## No-Mapping

```
    userMapping:
      type: "no-mapping"
      settings: {}
```

## Header-Mapping

```
securityProfiles:
  webapplication:
    userMapping:
      type: "header-mapping"
      settings:
        mappings:
          X-USER-PROVIDER: <<login-provider>>
          X-USER-ID: <<user-id>>
```