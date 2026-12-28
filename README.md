name: Gerar APK
on:
  push:
  workflow_dispatch:
jobs:
  apk:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'
      - name: Montar projeto Android
        run: |
          A=build-apk/app/src/main
          mkdir -p $A/assets $A/java/com/rubiks/tycoon
          HTML=$(ls rubiks_tycoon*.html | head -n 1)
          cp "$HTML" $A/assets/index.html
          curl -fsSL https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js -o $A/assets/three.min.js
          sed -i 's#https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js#three.min.js#' $A/assets/index.html

          cat > build-apk/settings.gradle <<'X'
          pluginManagement { repositories { google(); mavenCentral(); gradlePluginPortal() } }
          dependencyResolutionManagement { repositories { google(); mavenCentral() } }
          include ':app'
          X
          cat > build-apk/app/build.gradle <<'X'
          plugins { id 'com.android.application' version '8.7.3' }
          android {
              namespace 'com.rubiks.tycoon'
              compileSdk 35
              defaultConfig {
                  applicationId 'com.rubiks.tycoon'
                  minSdk 24
                  targetSdk 35
                  versionCode 1
                  versionName '1.0'
              }
          }
          X
          cat > $A/AndroidManifest.xml <<'X'
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
              <uses-permission android:name="android.permission.INTERNET"/>
              <application android:label="Rubik's Tycoon"
                  android:theme="@android:style/Theme.DeviceDefault.NoActionBar.Fullscreen">
                  <activity android:name=".MainActivity" android:exported="true"
                      android:configChanges="orientation|screenSize|screenLayout|smallestScreenSize|keyboardHidden">
                      <intent-filter>
                          <action android:name="android.intent.action.MAIN"/>
                          <category android:name="android.intent.category.LAUNCHER"/>
                      </intent-filter>
                  </activity>
              </application>
          </manifest>
          X
          # o apóstrofo precisa de escape no nome do app
          sed -i "s/Rubik's Tycoon\"/Rubik\\\\'s Tycoon\"/" $A/AndroidManifest.xml
          cat > $A/java/com/rubiks/tycoon/MainActivity.java <<'X'
          package com.rubiks.tycoon;
          import android.app.Activity;
          import android.os.Bundle;
          import android.webkit.WebChromeClient;
          import android.webkit.WebSettings;
          import android.webkit.WebView;

          public class MainActivity extends Activity {
              private WebView web;
              @Override protected void onCreate(Bundle b) {
                  super.onCreate(b);
                  web = new WebView(this);
                  WebSettings s = web.getSettings();
                  s.setJavaScriptEnabled(true);
                  s.setDomStorageEnabled(true);
                  s.setAllowFileAccess(true);
                  s.setMediaPlaybackRequiresUserGesture(false);
                  web.setWebChromeClient(new WebChromeClient());
                  web.setFitsSystemWindows(true);
                  setContentView(web);
                  web.loadUrl("file:///android_asset/index.html");
              }
              @Override protected void onPause() { super.onPause(); web.onPause(); }
              @Override protected void onResume() { super.onResume(); web.onResume(); }
          }
          X
      - name: Compilar
        run: gradle -p build-apk assembleDebug
      - uses: actions/upload-artifact@v4
        with:
          name: RubiksTycoon-APK
          path: build-apk/app/build/outputs/apk/debug/app-debug.apk
