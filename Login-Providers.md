With the login providers settings you can specify one or multiple ways users can authenticate themselves.
The name of the login provider specifies the Sign-in endpoint your application needs to call to login the user. The Sign-in endpoint is always `/auth/{name of the login provider}/login`

For example with the following configuration your application need redirect the user `to https://example.com/auth/youriam/login`

```yaml
hosturi: https://example.com
loginProviders:
  youriam:
    type: oidc
    with:
      authEndpoint: https://youriam.com/auth
      tokenEndpoint: https://youriam.com/token
      clientId: foo
      clientSecret: env:IAM_CLIENT_SECRET
      scopes: [ "openid", "email" ]
```

Currently the following two type providers are supported:
- `oidc`can be used for any public or private identity provider that implements oidc
- `github` implements GitHub Oauth2 based authentication



## Sample configuration for different identity providers

### Google
```yaml
    google:
        type: oidc
        with:
          authEndpoint: https://accounts.google.com/o/oauth2/auth
          tokenEndpoint: https://oauth2.googleapis.com/token
          clientId: <google client id>
          clientSecret: <google client secret>
          scopes: [ "openid", "email" ]
```
### Auth0
```yaml
  auth0:
    type: oidc
    with:
        authEndpoint: https://<yourdomain>.auth0.com/authorize
        tokenEndpoint: https://<yourdomain>.auth0.com/oauth/token
        clientId: < auth0 client id>
        clientSecret:  < auth0 client secret>
        scopes: [ "openid", "email" ]
```
### GitHub
Github does not implement OIDC. This is why we need to use the special github driver.
```yaml
github:
    type: github
    with:
      authEndpoint: https://github.com/login/oauth/authorize
      tokenEndpoint: https://github.com/login/oauth/access_token
      clientId: <your github client id>
      clientSecret: env:GITHUB_CLIENT_SECRET
      scopes: [ "user", "email" ]
```