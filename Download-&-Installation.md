To download the SDK use this link or use the **Download ZIP** button from the repository.

[![](http://public.gameanalytics.com/resources/images/sdk_doc/general/btn_download.png)](https://github.com/GameAnalytics/GA-SDK-ANDROID/archive/master.zip)

Install **Google Play Services** from the Android SDK manager (it is listed under the 'Extra' folder) and make sure to add its dependencies to the app module's **build.gradle** and the app's **AndroidManifest.xml**.

**build.gradle**
```yaml
 dependencies {
    //... (other dependencies)

    compile 'com.google.android.gms:play-services:7.5.0'

    //... (other dependencies)
}
```

**AndroidManifest.xml**
```xml
<application
    android:allowBackup="true"
    android:icon="@mipmap/ic_launcher"
    android:label="@string/app_name"
    android:theme="@style/AppTheme" >

        <!-- Other application stuff -->

        <meta-data android:name="com.google.android.gms.version" android:value="@integer/google_play_services_version" />

        <!-- Other application stuff -->
</application>
```

Unzip the files and add to your Android Studio project.
- **TODO.h**  
  INFO.

- **TODO.a**  
  INFO.

<br>
Select to 'copy the files' into your project.

<br><br>
[**NEXT &nbsp;→**](Configure Android Studio)
