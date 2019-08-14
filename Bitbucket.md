[Bitbucket Cloud Plugin](https://github.com/Chimerapps/bitbucketcloud-api) is used to for the implementation of the Bitbucket Cloud Api.

### What is it?

Bitbucket will be used to create a pull request from your command line.

### Before you start

To enable Bitbucket you need to make sure that you have done the [Setup](https://github.com/icapps/android_gradle_build/wiki/Setup) before you continue with this post. 

### Configure Bitbucket

#### Config

```
    bitbucket {
        user = "repoUser"
        token = System.getenv('BITBUCKET_APP_KEY')                 //Bitbucket username that is linked to the app key. If unspecified, the value of user is used
        tokenUser = System.getenv('BITBUCKET_USER')          //Bitbucket app key, see https://github.com/Chimerapps/bitbucketcloud-api
        prBranch = "develop"                                    //Branch to create the PR to. Defaluts to 'develop'
    }
```

### Extra info

If you want more extra info you should look at the [original plugin itself](https://github.com/Chimerapps/bitbucketcloud-api
