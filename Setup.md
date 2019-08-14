**Setup**

[ ![Download](https://api.bintray.com/packages/icapps/maven/icapps-build-gradle-plugin/images/download.svg) ](https://bintray.com/icapps/maven/icapps-build-gradle-plugin/_latestVersion)

Import in root gradle 

```
    buildscript {
        repositories {
            ...
        	maven { url "https://dl.bintray.com/icapps/maven" }
                maven { url "https://dl.bintray.com/nicolaverbeeck/maven" }
            ...
        }
        dependencies {
            ...
            classpath "com.icapps.build.gradle:plugin:$icapps_build_gradle_plugin"
            ...
        }
    }
```
  
Apply the plugin by adding next command at the top of your app/build.gradle file

    apply plugin: 'icapps-build-gradle-plugin'

**Config**

Add the `iCappsBuildConfig` at the bottom of you `app/build.gradle` file 

```
    iCappsBuildConfig {
    }
```