To use the SDK in Android Studio it is required to install **Google Play Services** from the Android SDK manager (it is listed under the 'Extra' folder) and make sure to add its dependencies to the app module's **build.gradle** and the app's **AndroidManifest.xml**. Also make sure **compileSdkVersion** is set to 22 in the app module's **build.gradle**. Also remember to add permissions as seen in the code sample for **AndroidManifest.xml** (billing is only needed if IAP is used).

**build.gradle**
```yaml
android {
    compileSdkVersion 22
    // (more Android stuff)
}

dependencies {
    //... (other dependencies)

    compile 'com.google.android.gms:play-services:7.5.0'

    //... (other dependencies)
}
```

**AndroidManifest.xml**
```xml

<!-- Rest of AndroidManifest.xml -->

<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
<uses-permission android:name="android.permission.READ_PHONE_STATE" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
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

<!-- ![](http://public.gameanalytics.com/resources/images/sdk_doc/native_ios/xcode_libs.png?nocache=1) -->


<br>
Now you are ready to write some code!

<br><br>
[**NEXT &nbsp;→**](Using the SDK)