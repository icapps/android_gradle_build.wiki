For our pull request jobs we want to have an easy task that can be run. To check if our code still meets all our requirements.

### What is it?

In the pr job we combine al the code checks and validations configured in in this plugin.

 - detekt
 - lint
 - unit tests
 - ui tests

each code check can be configured in this plugin itself. Because for some projects one of the above is not required.

### Before you start.

To enable pr you need to make sure that you have done the [Setup](https://github.com/icapps/android_gradle_build/wiki/Setup) before you continue with this post. 

### Configure pr

