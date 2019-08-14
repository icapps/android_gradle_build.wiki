[PlayStore](https://play.google.com/store?hl=en) is used to make sure we can upload our apps to the PlayStore with a single command.
[PlayStore Publisher Plugin](https://github.com/Triple-T/gradle-play-publisher) is used to for the implementation of the PlayStore publishing.

### What is it?

PlayStore will allow you to upload your apk to PlayStore with 1 command. This is handled by the [PlayStore Publisher Plugin](https://github.com/Triple-T/gradle-play-publisher). This plugin has only included the PlayStore Publisher plugin to make sure we have only 1 config file in our build.gradle. This makes it easy to setup a new project.

This plugin will handle the version of PlayStore Publisher plugin for you so there is no need to import or define a PlayStore Publisher plugin version. This plugin should always be using the last version of PlayStore Publisher plugin. If this is not the case. [Please create a GitHub issue for it.](https://github.com/icapps/android_gradle_build/issues/new)

### Before you start

To enable AppCenter you need to make sure that you have done the [Setup](https://github.com/icapps/android_gradle_build/wiki/Setup) before you continue with this post. 

### Configure PlayStore

#### Simple config

```
    playStore {
        serviceAccountEmail = 'your-play-store-account-email'   //Your email adress that will be used to authenticate with Google Play Console
        pk12File = file("${projectDir}/signing/key.p12")        //The file that will be used for authenticating with the Google Play Console
    }
```

#### All config options

```
    playStore { 
        serviceAccountEmail = 'your-play-store-account-email'   //Your email adress that will be used to authenticate with Google Play Console
        pk12File = file("${projectDir}/signing/key.p12")        //The file that will be used for authenticating with the Google Play Console
        track = "alpha"                                         //The track where your bill wil be deployed. Possible Options: (alpha, beta, rollout, production). Default: alpha
        userFraction = 0.1                                      //The track where your bill wil be deployed. Possible Options: value from 0 to 1. Default: 0.1
        untrackOld = false                                      //The track where your bill wil be deployed. Possible Options: (true,false). Default: false
    }   
```

### Extra info

If you want more extra info you should look at the [original plugin itself](https://github.com/Triple-T/gradle-play-publisher)
