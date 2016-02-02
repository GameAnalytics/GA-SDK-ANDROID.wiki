To use the SDK in Android Studio it is required to install **Google Play Services** from the Android SDK manager (it is listed under the 'Extra' folder) and make sure to add its dependencies to the app module's **build.gradle** and the app's **AndroidManifest.xml**. Also make sure **compileSdkVersion** is set to 23 in the app module's **build.gradle**. Also remember to add permissions as seen in the code sample for **AndroidManifest.xml** (billing is only needed if IAP is used).

**build.gradle (using jar)**
```yaml
android {
    compileSdkVersion 23
    // (more Android stuff)
}

dependencies {
    //... (other dependencies)

    compile 'com.google.android.gms:play-services-basement:8.3.0'
    compile 'com.google.android.gms:play-services-ads:8.4.0'
    compile 'com.android.support:appcompat-v7:23.1.1'

    //... (other dependencies)
}
```

**build.gradle (using aar)**
```yaml
android {
    compileSdkVersion 23
    // (more Android stuff)
}

dependencies {
    //... (other dependencies)

    compile project(':gameanalytics')
    // assuming you have imported the aar and used 'gameanalytics' for its module name
    compile 'com.android.support:appcompat-v7:23.1.1'

    //... (other dependencies)
}
```

**AndroidManifest.xml (only for jar)**
```xml

<!-- Rest of AndroidManifest.xml -->

<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />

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

<br>
Add the following line along with your activity entry, to avoid getting the activity destroyed and created each the screen orientation changes (if your game allows that) which will create a new session each time:
```xml
android:configChanges="orientation|screenSize|keyboardHidden"
```
<br>
```xml
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```

>:bulb:
> WRITE_EXTERNAL_STORAGE is not needed anymore when using v2.3.1 and above. On API Level 19 and above context.getExternalCacheDir() is used (or else context.getCacheDir() if no external storage is available). If you want to use context.getExternalCacheDir() for API Level 18 and below you have to add the write permission or else it will just use context.getCacheDir().

<br>
Now you are ready to write some code!

<br><br>
[**NEXT &nbsp;→**](Using the SDK)