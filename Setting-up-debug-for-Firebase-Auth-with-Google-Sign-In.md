### Preliminary Notes
/!\ **WARNINGS** Some emulator does not support Google SignIn. Indeed some are not supporting Google Play Services which are needed to use Google SignIn Features ! [Docs about it here](https://www.codewithhussain.com/2021/09/comgoogleandroidgmscommonapiapiexceptio.html)


### Precedury to setup
Here are the steps to follow if you want to debug/use the Google Sign-In feature if you build the application.

- Open your project in android studio.
- First verify that "Do not build Gradle task list during Gradle Sync" is uncheck

<img src=https://user-images.githubusercontent.com/61186830/164025372-eae2d3bd-df0b-4fa1-bd5e-08fe7829726c.png>
<img src=https://user-images.githubusercontent.com/61186830/164048679-d869feb6-81f2-4380-af96-3f2551a34fcf.png width=800>

- Gradle sync
- Then Generate the signing report

<img src=https://user-images.githubusercontent.com/61186830/164049430-73f216db-5869-4d85-acf3-a1fe07ed39dd.png>

It will create an output like that:

----

Variant: debugAndroidTest

Config: debug

Store: [path]

Alias: AndroidDebugKey

MD5: [???]

SHA1:  [???]

SHA-256: [???]

Valid until: Monday, 19 December 2050

----

- Finally copy the above SHA1 or SHA256 into the SHA certificate section of the app: [here](https://console.firebase.google.com/project/vibester-sdp/settings/general/android:ch.sdp.vibester)

### Generate For Release
Get the SHA-1 following this tutorial: https://stackoverflow.com/questions/34933380/sha1-key-for-debug-release-android-studio-mac-how-to-generate-sha1-release-k
