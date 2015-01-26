## Installation :

1. Download Android Studio and Linux SDK [here](http://developer.android.com/sdk/index.html)
2. Unzip Android Studio and launch it (_./install_folder/bin/studio.sh_)
3. Go to "Options/Structures", select the SDK folder and choose your jdk
4. Import the project (select a non android-studio project)
5. Done

## Problems : 

### For any problems: 
Android Studio can give a solution : read the Android Studio status

### If Android Studio status shows nothing :
1. Remove _.android_ _.AndroidStudio Folders_
2. Got to _File->Restart_ and invalidate cache
3. Retry

### Could not find java version : 
1. Install Java jdk (Oracle)
2. Go to _File->Other Settings->Default Project Structure->SDKs_
3. Choose your jdk path

### Error: You are using an old, unsupported version of Gradle : 
Open up the "build.gradle" file and alter this line (select your version):
`classpath 'com.android.tools.build:gradle:0.7.+'`

### Device unrecognized (appears as" ??????"/doesn't appear) in Android Studio:
1. Type in terminal "adb server-start"
2. Check your device is in developer mode
3. Plug in your device
4. Check _debug USB_ is activated in developer option
5. Click on notification " Connected as device ..."  when your device is plugged
6. Turn on "Connected as Camera"
7. If the problem persists, try to close Android Studio, type "adb kill all && adb server-start" then restart Android Studio

### Other Known Issues : 
[Use the official Website](http://tools.android.com/knownissues)