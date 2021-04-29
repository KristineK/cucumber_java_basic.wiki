1. Clone Project:
  ![Alt text](https://github.com/KristineK/selenium_java_basic/blob/master/img/setup/git_clone.png?raw=true "setup git_clone")
  ![Alt text](https://github.com/KristineK/selenium_java_basic/blob/master/img/setup/git_clone_cucumber.png?raw=true "setup git_clone_cucumber")

2. In IDEA check in project structure, that:
     * Project settings:
     ![Alt text](https://github.com/KristineK/cucumber_java_basic/blob/master/img/project_settings.png?raw=true "Project Settings")
     * Modules settings:
     ![Alt text](https://github.com/KristineK/cucumber_java_basic/blob/master/img/module_settings.png?raw=true "Module Settings")

## When executing tests I see an error that I have version of Chrome XX, but driver supports Chrome YY

![Alt text](https://github.com/KristineK/selenium_java_basic/blob/master/img/chromedriver_version_error.png?raw=true "chrome driver error")


[Check your Chrome version (if link doesn't work google "chrome version check")](https://support.google.com/chrome/answer/95414)
Then go to [chrome driver download site (again if link doesn't work google "download chromedriver")](https://chromedriver.chromium.org/downloads) and download the version of driver which is correct for your browser version, which you checked before. 
Move replace the existing chrome driver in the `lib` folder with the one you just downloaded.


## In case you are running it on Mac
And you see error ""chromedriver" cannot be opened because the developer cannot be verified":

![Alt text](https://github.com/KristineK/selenium_java_basic/blob/master/img/mac_error.png?raw=true "mac error")

Open terminal, go into the "project folder"/lib. (So if you cloned it to /Users/username/code/selenium_java_basic, do:

`cd /Users/username/code/cucumber_java_basic/lib`

And then execute:

`xattr -d com.apple.quarantine chromedriver`
