Sample configuration for different identity providers
## Google
```yaml
  google:
    authEndpoint: https://accounts.google.com/o/oauth2/auth
    tokenEndpoint: https://oauth2.googleapis.com/token
    clientId: <google client id>
    clientSecret: <google client secret>
    scopes: [ "openid", "email" ]
```
## Auth0
```yaml
  auth0:
    authEndpoint: https://<yourdomain>.auth0.com/authorize
    tokenEndpoint: https://<yourdomain>.auth0.com/oauth/token
    clientId: < auth0 client id>
    clientSecret:  < auth0 client secret>
    scopes: [ "openid", "email" ]
```
## GitHub
Github does not implement OIDC. This is why we need to use the special github driver.
```yaml
  github:
    authEndpoint: https://github.com/login/oauth/authorize
    tokenEndpoint: https://github.com/login/oauth/access_token
    driver: github-driver
    clientId: <github client id>
    clientSecret: <github client secret>
    scopes: [ "user", "email" ]
```