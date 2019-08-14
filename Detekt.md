[Detekt](https://github.com/arturbosch/detekt) is used to make sure we keep a clean and consistent code style.

### What is it?

Detekt is a plugin that can be used for code checks to make sure your code always meets the team requirements.
You can define your own rules but this plugin gives you a default set of rules defined by the android team at icapps. [Baseline](https://github.com/icapps/android_gradle_build/blob/master/src/main/resources/default-baseline.xml) & [Rule Set](https://github.com/icapps/android_gradle_build/blob/master/src/main/resources/default-detekt.yml)

This plugin will handle the version of detekt for you so there is no need to import or define a detekt version. This plugin should always be using the last version of detekt. If this is not the case. [Please create a GitHub issue for it.](https://github.com/icapps/android_gradle_build/issues/new)

### Before you start.

To enable detekt you need to make sure that you have done the [Setup](https://github.com/icapps/android_gradle_build/wiki/Setup) before you continue with this post. 

### Configure detekt

#### Simple config
```
    detekt {
    }
```

#### Extra config
```
    detekt {
        input = files("src/main/kotlin")                                //Sources folder
        filters = ".*/resources/.*,.*/build/.*"                         //Files that match filter will not be tested
        config = files("$projectDir/../codecheck/detekt-config.yml")    //Detekt config that will be used
        baseline = file("$projectDir/../codecheck/detekt-baseline.xml") //Baseline for code or files that should not be checked.
        failFast = true                                                 //failfast when only 1 error occurs
    }
```

### Extra info

If you want more extra info you should look at the [original plugin itself](https://github.com/arturbosch/detekt)

