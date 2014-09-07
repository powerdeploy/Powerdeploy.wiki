A filesystem based configuration repository is a simple way to start if you don't have a system in place already and lends itself well to versioning using the tools you already use (Git, Mercurial, etc.), so Powerdeploy includes support for using a [filesystem structure](Filesystem-Store) as a configuration source.

## Structure
```
/
|-- app/
    |-- MyWebApplication/
        |-- 1.0.0/
            |-- development.settings.pson
            |-- integration.settings.pson
            |-- production.settings.pson
            |-- settings.pson
|-- env/
    |-- development.settings.pson
    |-- integration.settings.pson
    |-- production.settings.pson
    |-- settings.pson
|-- settings.pson



/
-- settings.pson
-- app/
---- MyWebApplication/
------ 1.0.0/
-------- Development/
-------- Integration/
-------- Production/
-- env/
---- Development/
------settings.pson
---- Integration/
---- Production/
```

## Adding Configuration for an app

##Adding configuration for an environment##
Environment variables are useful for values that version and change with the environment and not with versions of the application.  Two common scenarios where variables are likely to change with the environment, at a different rate than the application, are the location of other services in the environment and the context in which your application will run.

### Advertising environment services
Often, multiple applications or other dependencies will be available in an environment and you'd like to advertise the location of these dependencies for every application and version that might require them.  

You can use environment variables to make these available.  Common shared dependencies might be:

* Databases (connection strings)
* Web services (URLs)
* Message queues (queue paths)
* File shares (file system paths)

### Managing Context
Many times you will need to configure a specific application but the actual value of the variable is under the control of an infrastructure team or is expected to change at the same rate or time as application releases.  Common uses are:

* API keys
* User IDs
* Passwords (make sure you encrypt these)

Note that either scenario works the same from a configuration perspective.  You specify variables at the environment level and they can be used (explicitly) by applications when they are deployed.  

> Remember that these are _deployment-time_ configuration variables.  They won't change running applications when they are updated.  If you update an environment setting due to a change in the environment (relocating a database, changing a password, moving a web service), you'll need to redeploy the application for the settings to be effective.

Environment variables are retrieved from the `env\<environment-name>\settings.pson` file where your configuration is stored.

## Referencing placeholders
- deployment time, not run time
- 'myvalue' = "${env:CRS_USER_ACCOUNT_NAME}" (resolve)
- env for stuff that versions with environment (passwords :o, endpoint urls, etc.)
- app for stuff that versions with the app... may reference environment stuff
- env-agnostic settings is the default, not the override... an endpoint might have the same value in every environment
- support for encrypted values (using dpapi on the machine + users reading configuration)
- adding new versions of settings applies them for future versions until the next version is added
- environment settings are never used unless referenced by application settings

## Example
It's probably helpful to see what happens when variables are requested given some files with variables in them.  The example files are located in the `Examples\Variables` folder with the Powerdeploy module.

Assume that we have specified settings for the `acceptance` environment.

```powershell
# settings\env\acceptance\settings.pson
@{
    'PaymentServiceUrl' = 'http://paymentsite.local/uat'
    'SqlDatabase' = 'Data Source=DBServer\uat;Initial Catalog=AppData;Integrated Security=True;'
}
```

Also assume that we've specified settings for version `1.0.0` of the `MyWebSite` application

```powershell
# settings\app\MyWebsite\1.0.0\settings.pson
@{
    'HostUrl' = 'http://localhost:8888'
    'DebugLevel' = 'Verbose'
    'OtherServiceUrl' = 'http://otherhost:8122/getvalues'
    'ApiVersion' = '1.0.0'
    'DbConnection' = '${env:SqlDatabase}'
}
```

and settings for the `acceptance` environment for the application.

```powershell
# settings\app\MyWebsite\1.0.0\acceptance\settings.pson
@{
    'DebugLevel' = 'Warn'
    'OtherServiceUrl' = 'http://otherhost:8124/getvalues'
}
```
