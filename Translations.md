The icapps translations tool is used to make sure we have our translations in a centralized location. So our clients can update the understanding of the android translations system.

### What is it??

The icapps translations tool will replace all your translations given on your configuration in this plugin. 

### Before you start

To enable icapps translations you need to make sure that you have done the [Setup](https://github.com/icapps/android_gradle_build/wiki/Setup) before you continue with this post. 

### Configure icapps translations

#### Simple Config

```
    translations {
        apiKey = "your-icapps-translations-api-key"     //The token that will be used to authenticate with iCapps Translations
        fileName = "translations.xml"                   //Name of the translations file. By changing the name to translations you wont get conlficts with hardcoded strings Default: strings.xml
        defaultLanguage = "en"                          //English will be stored in values/{fileName} instead of values-en/{fileName}
    }
```

#### All config options

```
    translations {
        apiKey = "your-icapps-translations-api-key"     //The token that will be used to authenticate with iCapps Translations
        fileName = "strings.xml"                        //Name of the translations file. Default: strings.xml
        sourceRoot = "src/main/res"                     //The location where the translation files will be saved. Default: src/main/res
        defaultLanguage = "en"                          //English will be stored in values/{fileName} instead of values-en/{fileName}
        
        languageRename { languageCode ->                //Default is identity transformation (return languageCode)
            return languageCode
        }
        sourceRootProvider { languageCode ->            //Function that provides source root based on language code (this is the raw language code)
            def renamed = languageRename(languageCode)
            return sourceRoot.replace("{language}", (renamed == null) ? languageCode : renamed)
        }
        
        fileNameProvider { languageCode ->              //Function that can generate different file names based on language code (this is the raw language code)
            return fileName
        }
        
        folderProvider { languageCode ->                //Function that provides the folder based on the (raw) language code
            def renamed = languageRename(languageCode)
            return "values-"+(renamed == null) ? languageCode : renamed)
        }
        
        languageFilter { language ->                    //Function that filters languages. The language passed is the raw language code
            return true
        }   
    }
```

### Extra info

If you want more extra info you should look at the [original plugin itself](https://github.com/Chimerapps/icapps-translations-gradle-plugin)