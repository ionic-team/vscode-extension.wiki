### Version 1.0.0 / 0.0.12
- Validation is now done on bundle identifiers, build numbers and version numbers

### Version 0.0.11
- For install/uninstall/update write to output instead of a window that requires closing
- First run for web now shows the preview tab
- Performance improved by caching capacitor project and outdated packages

### Version 0.0.10
- When building/syncing show percentage (eg Building 65%)
- When building Will perform npm install if no node_modules folder present
- Ionic ClI comands are prefixed with npx to ensure that the local cli is used before global
- Scoped packages are placed in a subfolder. Eg @capacitor, @ionic etc
- Packages are sorted alphabetically
- Fix for preview of app in Editor (2 panes opened)
- Add phone layout to web preview with button for app restart

### Version 0.0.9
- Preview app in VS Code Editor added as an option
- Option to install new packages
- Option to uninstall packages
- Allow JAVA_HOME to be set (to allow building with different version of Java)
- Settings are now applied immediated (do not require a refresh)
- Build command now uses ionic build
- Production flag setting now correctly works
- When rerunning an operation the previous operation is cancelled

### Version 0.0.8
- Handle scenarios with iOS and Android have different bundle ids, display names or version numbers
- Fix for ensuring environment variables like JAVA_HOME are used when running tasks

### Version 0.0.7
- commands running sync will set an environment variable of LANG=en_US.UTF-8 (To avoid cocoapods error)
- Sync option no longer shown if not using Capacitor
- Option to run on native device not shown if @capacitor/ios or @capacitor/android not used

### Version 0.0.6
- Operations that have errors should no longer cause "Operation X already running"
- Fix for projects without iOS or Android integration (toString undefined error)

### Version 0.0.5
- Ability to set Bundle Id, Version Number, Build Number and Display Name of app
- Handle when a user uses spaces in an app name when creating a project

## Creating Ionic Projects
- Open an Empty Folder
- In the Ionic extension choose a starter project
- Your project will be created ready to run
![Video of creating a project](https://vs-ionic.netlify.app/videos/new-project.gif)

## Running on Android
- Run your app on your chosen simulator or connected Android device
- Changes to source code is instantly updated using Live Reload
![Video of running on Android](https://vs-ionic.netlify.app/videos/run-on-android.gif)

## Running on iOS
- Run your app on your chosen simulator or connected iOS device
- Changes to source code is instantly updated using Live Reload
![Video of running on iOS](https://vs-ionic.netlify.app/videos/run-on-ios.gif)

## Adding Capacitor
- Integrate Capacitor into an existing web application or SPA
![Video of adding Capacitor](https://vs-ionic.netlify.app/videos/web-native.gif)

## Upgrading Packages
- Upgrade dependencies to the latest version
![Video of upgrading packages](https://vs-ionic.netlify.app/videos/upgrade-packages.gif)

## Capacitor Migration
- Migrate a Cordova project to Capacitor
- Incompatible plugins are flagged
- Equivalent Capacitor plugins are identified and replaced
- Unrequired plugins are removed
![Video of migrating to Capacitor](https://vs-ionic.netlify.app/videos/cap-migration.gif)
