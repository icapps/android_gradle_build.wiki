For our pull request jobs, we want to have an easy task that can be run. To check if our code still meets all our requirements.

### What is it?

In the pr job, we combine al the code checks and validations configured in this plugin.

 - detekt
 - lint
 - unit tests
 - ui tests

each code check can be configured in this plugin itself. Because for some projects one of the above is not required.

### Before you start.

To enable pr you need to make sure that you have done the [Setup](https://github.com/icapps/android_gradle_build/wiki/Setup) before you continue with this post. 

### Configure pr

#### Simple config

```
    pr {
    }
```

#### Extra config

```
    pr {
        lintVariant = "your-variant-for-lint-check"         //This build variant will be used for the lint check in your pr build. Default: ("release" if exists, otherwise the first debuggable build type) 
        unitTestVariant = "your-variant-for-unit-testing"   //This build variant will be used for the unit testing in your pr build. Default: ("release" if exists, otherwise the first debuggable build type)
    }
```

#### All config options

```
    pr {
        lint = true                                     //Will be used to enable lint for the pr builds. Possible options: (true / false). Default: true
        detekt = true                                   //Will be used to enable detekt for the pr builds. Possible options: (true / false). Default: true
        unitTest = true                                 //Will be used to enable unit testing for the pr builds. Possible options: (true / false). Default: true
        deviceTest = true                               //Will be used to enable device testing for the pr builds. Possible options: (true / false). Default: false
        lintVariant = "your-lint-variant"               //This build variant will be used for the lint check in your pr build. Default: ("release" if exists, otherwise the first debuggable build type) 
        unitTestVariant = "your-unit-test-variant"      //This build variant will be used for the unit testing in your pr build. Default: ("release" if exists, otherwise the first debuggable build type)
        deviceTestVariant = "your-device-test-variant"  //This build variant will be used for the device testing in your pr build. Default: ("release" if exists, otherwise the first debuggable build type)
    }
```