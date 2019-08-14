[AppCenter](https://appcenter.ms) is used to make sure we can upload our apps to AppCenter with a single command.
[AppCenter Plugin](https://github.com/Chimerapps/gradle-appcenter-android-plugin) is used to for the implementation of the AppCenter Api.

### What is it?

AppCenter will allow you to upload your apk to AppCenter with 1 command. This is handled by the [AppCenter Plugin](https://github.com/Chimerapps/gradle-appcenter-android-plugin). This plugin has only included the AppCenter plugin to make sure we have only 1 config file in our build.gradle. This makes it easy to setup a new project.

This plugin will handle the version of AppCenter for you so there is no need to import or define a AppCenter version. This plugin should always be using the last version of AppCenter. If this is not the case. [Please create a GitHub issue for it.](https://github.com/icapps/android_gradle_build/issues/new)

### Before you start

To enable AppCenter you need to make sure that you have done the [Setup](https://github.com/icapps/android_gradle_build/wiki/Setup) before you continue with this post. 

### Configure AppCenter

#### Simple config

```
    appCenter{
        apiKey = 'your-api-key'
        appOwner = 'your-organization-name'
        applicationIdToAppName = { applicationId ->
            return 'your-appcenter-app-name'
        }
    }
```

#### All config options

```
    appCenter {
        apiKey = '<your api key here>'
        appOwner = '<your appcenter app owner name here>'
        notifyTesters = false
        releaseNotes = '<your release notes here, markdown is supported by appcenter>'
    
        //Provide one of variantToAppName, applicationIdToAppName, flavorToAppName.
        //These methods can return null if this variant/app name does not support uploading to appcenter
        //NOTE: If the appname could not be found, no corresponding task will be generated
        //The app name is resolverd in the following order: applicationIdToAppName -> variantToAppName -> flavorToAppName
        applicationIdToAppName = { applicationId ->
            //Map application ids to appcenter app name
            return '<appcenter app name for this application id>'
        }
        flavorToAppName = { flavorName ->
            //Map flavors to appcenter app name
            return '<appcenter app name for this flavor>'
        }
        variantToAppName = { variantName ->
            //Map variants to appcenter app name
            return '<appcenter app name for this variant>'
        }
        
        //Which testers or groups to distribute to. Defaults to 'collaborators'. Must contain at least 1 entry
        testers = ['collaborators', ...]
    }
```

### Extra info

If you want more extra info you should look at the [original plugin itself](https://github.com/Chimerapps/gradle-appcenter-android-plugin)
