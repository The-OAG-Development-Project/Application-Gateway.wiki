This section introduces you to the configuration of OAG. It explains what configuration exists and how they work.

## OAG Configuration File

All functionality of OAG is configured via a central configuration file in the YAML format. You can specify the path of the configuration file via the `OAG_CONFIG_PATH` environment variable. If you don't specify the location, OAG checks if there is a file called `sample-config.yaml` in the current working folder. (Per default OAG releases contain a sample configuration file.)

Besides the configuration file that is loaded during start-up there is also a default configuration. During startup the two files are merged but settings from the custom configuration have precedence. If you want to take a look at the default configuration you finde it [here](https://github.com/gianlucafrei/Application-Gateway/blob/main/oag/src/main/resources/default-config.yaml).

### Configuration file syntax
The configuration file is in YAML format. For details about the specific parts of the configuration please take a look at the following chapters.

You can reference environment variables by using `env:<ENV_NAME>`. This way during deserialisation of the configuration file OAG will replace the content of the setting with the value of the environment variable. This is useful for sensitive settings such as client_secrets. e.g. `clientSecret: env:GITHUB_CLIENT_SECRET` will set the value of the environment variable GITHUB_CLIENT_SECRET as the value of the clientSecret. This currently only works for settings that are strings.