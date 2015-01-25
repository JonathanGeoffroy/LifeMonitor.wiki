## Installation :

1. Download Android Studio and Linux SDK [Here](http://developer.android.com/sdk/index.html)
2. Unzip Android Studio and launch it (./install_folder/bin/studio.sh)
3. Go to "Options/Structures", select the SDK folder and choose your jdk
4. Import the project (select a non android-studio project)
5. Done

## Problems : 

### For any Problems : 
Android Studio can gave a solution : Read the Android Studio status

If nothing : 

1. Remove .android .AndroidStudio Folders
2. Got to File->Restart and invalidate cache
3. Retry

### Could not find java version : 
1. Install Java jdk (Oracle)
2. Go to File->Other Settings->Default Project Structure->SDKs
3. Choose your jdk path

### Error: You are using an old, unsupported version of Gradle : 

Open up the "build.gradle" file and alter this line (select your version):

`classpath 'com.android.tools.build:gradle:0.7.+'`


### Other Known Issues : 
[Use the official Website](http://tools.android.com/knownissues)