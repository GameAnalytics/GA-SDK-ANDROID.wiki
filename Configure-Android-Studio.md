To use the SDK in Android Studio it is required to install **Google Play Services** from the Android SDK manager (it is listed under the 'Extra' folder) and make sure to add its dependencies to the app module's **build.gradle** and the app's **AndroidManifest.xml**. Also make sure **compileSdkVersion** is set to 24 in the app module's **build.gradle**. Also remember to add permissions as seen in the code sample for **AndroidManifest.xml** (billing is only needed if IAP is used).

#### build.gradle (using jar)
```gradle
android {
    compileSdkVersion 24
    // (more Android stuff)
}

dependencies {
    //... (other dependencies)

    compile 'com.google.android.gms:play-services-base:10.2.1'
    compile 'com.android.support:appcompat-v7:24.2.0'

    //... (other dependencies)
}
```

#### build.gradle (using aar)
```gradle
android {
    compileSdkVersion 24
    // (more Android stuff)
}

dependencies {
    //... (other dependencies)

    compile project(':gameanalytics')
    // assuming you have imported the aar and used 'gameanalytics' for its module name
    compile 'com.android.support:appcompat-v7:24.2.0'

    //... (other dependencies)
}
```

#### AndroidManifest.xml (only for jar)
```xml

<!-- Rest of AndroidManifest.xml -->

<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>

<application
    android:allowBackup="true"
    android:icon="@mipmap/ic_launcher"
    android:label="@string/app_name"
    android:theme="@style/AppTheme" >

        <!-- Other application stuff -->

        <meta-data android:name="com.google.android.gms.version" android:value="@integer/google_play_services_version" />

        <!-- Other application stuff -->
</application>

<!-- Rest of AndroidManifest.xml -->
```

### Using Maven
In the project build.gradle file add the following to the repository section. 

``` gradle
maven { url 'http://maven.gameanalytics.com/release' }
```

In the same file you should make sure the following settings are at least supporting **version 24** for your app.  

``` gradle
compileSdkVersion 24
buildToolsVersion "24.0.2"
targetSdkVersion 24
```

&nbsp;

In the application build.gradle file add the following to the dependencies section.

``` gradle
// use latest version instead version number in this example
compile 'com.gameanalytics.sdk:gameanalytics-android:3.4.2'
```

### Storage permissions
**READ_EXTERNAL_STORAGE** and **WRITE_EXTERNAL_STORAGE** permissions are optional. If the user's device has Android API level 19 (Kitkat) or above, the SDK will try use **context.getExternalCacheDir()** (if it exists) to store its internal database, as the database can reach up to 10MB if the user keeps being offline for longer periods of time while playing to still be able to send the events when the user is back online. If the device is less than Android API level 19 (Kitkat) but if **READ_EXTERNAL_STORAGE** and **WRITE_EXTERNAL_STORAGE** permissions have been added the SDK will also try to use **context.getExternalCacheDir()**. If the none of the previous mentioned conditions have been met, then **context.getCacheDir()** will be used for storage of the internal database.

### Orientation change configuration
If your game can change orientation then each time the orientation changes it will cause the activity to destroy and be recreated. This will **create a new session** in the SDK. To avoid this it is **very important** to add the following line along with your activity entry in the AndroidManifest.xml file

```xml
android:configChanges="orientation|screenSize|keyboardHidden"
```

Here is an example of an activity entry inside the AndroidManifest.xml
```xml
<activity
    android:name=".MainActivity"
    android:configChanges="orientation|screenSize|keyboardHidden"
    android:label="@string/app_name" >
        <intent-filter>
            <action android:name="android.intent.action.MAIN" />
            <category android:name="android.intent.category.LAUNCHER" />
        </intent-filter>
</activity>
```

### Optional fallback option for identifier (IMEI)
You have the option to enable IMEI as a fallback option for device identifier if you know some of your users' device don't have Google AID or Android ID available (which is used as device identifiers). This is most relevant for some Chinese devices, but this option requires you to add the following permission to the manifest file:

``` xml
<uses-permission android:name="android.permission.READ_PHONE_STATE"/>
```

Note since Android v6.0+ this permission has been marked as dangerous and therefore on these devices it is required to explicit ask the user for his or her permission via pop-up dialogue which will be shown once for the user to allow or deny the required permission.

Remember to add this to your activity class if you haven't handled the permission pop-up response before the SDK pops its own permission window up:

``` java

@Override
public void onRequestPermissionsResult(int requestCode, String[] permissions, int[] grantResults)
{
    if (requestCode == GAPlatform.GA_PERMISSIONS_REQUEST_READ_PHONE_STATE)
    {
        GAPlatform.updatedIMEI();
    }
}

```

Now you are ready to write some code!

&nbsp;

[**NEXT &nbsp;→**](Using-the-SDK)