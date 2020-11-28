Security profiles allow you to define different security behavior for different routes. Nelly already comes with a predefined set of security profiles that cover most use-cases. However, you can always add your own profile in the config file or overwrite a default security profile.


## Predefined Profiles:

* `static`: This is for static content. It adds default security headers and only allowed the GET, HEAD, and OPTIONS method. If you have a single page application this is profile is suitable to host static application files.
* `webapplication`: This profile is suitable for most webapplications. It allows all default normal http methods and adds csrf protection via samesite cookie.
* `apiforspa` Use this profile if you have an API that is called from the web-browser. It adds csrf protection with the double submit cookit pattern. You need to implement the custom header when you call the api from your code.
* `apifornonebrowsers`  Use this profile only for apis that are not called from the browser. It removes most security functionality of Nelly.

You can see the detailed configuration of all predefined profiles in the default configuration file: https://github.com/gianlucafrei/nellygateway/blob/main/nellygateway/src/main/resources/default-config.yaml

## Details

A security profile consists of the following configuration values:

```yaml
   allowedMethods: [ "GET", "PUT", "POST"] # List if allowed http methods
   csrfProtection: doubleSubmitCookie # type of csrf protection
   responseHeaders: #Here you can add a set of response header
      Server: <<remove>> # Use <<remove>> to remove a header from the backend response
      X-Content-Type-Options: nosniff # Nelly adds the X-Content-Type-Options with the nosniff value to each response. Existing header will be overwritten.
      ... # You can add as many different headers as you want

```
