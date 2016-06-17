To download the SDK use this link or use the **Download ZIP** button from the repository.

[![](http://public.gameanalytics.com/resources/images/sdk_doc/general/btn_download.png)](https://github.com/GameAnalytics/GA-SDK-ANDROID/archive/master.zip)

**jar**<br>
Unzip the files and add all files inside the GA/jar folder your Android Studio project in the relative paths specified below (where NAME_OF_MODULE could be 'app' or whatever your module is called).

- **NAME_OF_MODULE/libs/gameanalytics.jar**  
  Java library.

**aar**<br>
Unzip the files and import the **gameanalytics.aar** inside the GA/aar folder and import it by doing File->New->New Module...->Import .JAR/.AAR Package and the select the .aar file where you downloaded it to and give it subproject name like 'gameanalytics' for example.

####Using Maven repository
Add this to your repositories (inside the project build.gradle):

``` gradle
maven { url 'http://maven.gameanalytics.com/release' }
```

and add this to your dependencies (inside the app build.gradle):

``` gradle
// use latest version instead version number in this example
compile 'com.gameanalytics.sdk:gameanalytics-android:3.2.2'
```

<br><br>
[**NEXT &nbsp;→**](Configure Android Studio)
