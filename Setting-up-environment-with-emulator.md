### Note: ###  
It is possible to run React-native with either Expo or react-native run-android. Difficulties were found when trying to run third-party API's with expo thus resulting in the team choosing to run the application run-android.  

# Running with Expo #
This guide will help you set up your build environment so that the project can be viewed in an emulator.

Things that will need to be installed.
 - An IDE of your choosing - (VSCode, Android Studio, WebStorm, IntelliJ)
 - Android or iOS emulator (Android studio AVD and SDK installed) - https://developer.android.com/studio
 - Node.js installed (12.18.3) - https://nodejs.org/en/
 - Yarn - https://classic.yarnpkg.com/en/docs/install/#windows-stable

## Steps to getting things working ##
### Step 1 ###
Clone Github repository onto local device using GitBash, GitHub Desktop or similar

### Step 2 ###
Open cmd (Windows) or terminal(macOS or linux) 
run these cmds:  
 $ npm install -g expo-cli  
 $ yarn add expo  

### Step 3 ###
Open android studio  
On android studio splash screen (Close projects) click configure  
Select AVD Manager  
Open an existing Emulator or create a new one.
Select system image "R Download" and click download if not downloaded yet  
Run Emulator (see issues if there is an error)  

### Step 4 ###
Open code in chosen IDE.  
Open cmd line or terminal and navigate to project directory.  
Run CMD:  
$ expo start  
A new webpage will be open for expo.
Select Run on Android Emulator after Javascript packages have been installed.  

Once app is emulated editing the project in any IDE will update the app live without needing to rerun the application. Updates will take a short time between saving and propogation to the running instance. 

### Issues ###
#### "VT-x is disabled" ####
Occurs when trying to run the android emulator in Android Studio.  
 - follow instructions for your device brand
 - https://2nwiki.2n.cz/pages/viewpage.action?pageId=75202968#:~:text=Press%20F2%20key%20at%20startup,changes%20and%20Reboot%20into%20Windows.

#### Error: Cannot find module 'C:\Users\...\file.js" ####
Occurs when running $ expo start  
Shows initial warning as:  
"npm WARN deprecated core-js@2.6.11: core-js@<3 is no longer maintained and not recommended for usage due to the number of issues. Please, upgrade your dependencies to the actual version of core-js@3."  
 - It's implying that your dependencies need to be updated. Follow the link below:
 - https://stackoverflow.com/questions/59354180/error-please-upgrade-your-dependencies-to-the-actual-version-of-core-js3  

**Alternative Option**  
If this doesn't work to update your dependencies then try (CMD):
 - $ npm install -g expo-cli --force

# Running with React-Native run-android #
## Steps before running the command ##
### Setup Android SDK ###
Install Android SDK (if you haven't yet)
- Go to AndroidStudio -> Configure -> SDK Manager
- Tick Android 10.0+ (R) and click "Ok".
- After the install, copy the "Android SDK Location:"

### Add ANDROID_SDK_ROOT to Environment Variables ###
NOTE: If running on a mac I think this link will help  
https://apple.stackexchange.com/questions/106778/how-do-i-set-environment-variables-on-os-x  
- If you skipped the previous step, you'll need the location of the android sdk (found above)
- Right click your computer (This PC on mine) in File Explorer and select properties
- Select "Advanced system settings" on the left
- Select "Environment Variables..."
- In Uservariables select new...
- Set variable name to "ANDROID_SDK_ROOT"
- Set Variable value to the location of the android sdk (copied from before)
- Select OK then Ok out of everything
- Restart webstorm

## Running Project on Emulator ##
- Open the emulator
- Ensure you are running commands from the project directory
- In your terminal run: yarn (to ensure dependencies are up-to-date)
- Then run: react-native run-android 
- This will take 5-10min
- When it's completed, the application should start, starting with some configuring then finally opening the application
- After, the app will be accessible from the emulator as an icon (like installing a new app)
