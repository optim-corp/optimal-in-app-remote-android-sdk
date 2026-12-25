# Optimal In-App Remote SDK for Android

"Optimal In-App Remote SDK for Android" is a developer kit that provides remote assistance features for your Android app.
By incorporating this SDK into your Android application, you can provide remote assistance for your app using [Optimal Remote](https://www.optim.com/products-detail/top/40).

[iOS version is also available on GitHub.](https://github.com/optim-corp/optimal-in-app-remote-ios-sdk)

This documentation in Japanese is here: [日本語ドキュメント](README.md)

## Operating environment

- Operating Environment for app
  1. Android 5.0 - 17.0
  1. English / Japanese environment
     - The default language is English.
  1. Access to the Internet is required.
     - To connect via a proxy server, please refer to [CUSTOMIZE.en.md](./docs/CUSTOMIZE.en.md).
- Required development environment
  - Android Studio

## SDK features

### Screen sharing

SDK allows real-time sharing of your app's screen.

### Remote control feature

SDK allows your app to be operated by remote operators (help desks, customer support team, etc.).

### Highlighting

SDK allows remote operators to highlight and draw on the screen using a red marker, providing more efficient instructions to users.

### Finger indicator

SDK also allows remote operators to point to the specific area of the screen using a finger icon.

### Voice calls

SDK also provides VoIP voice calls between app user and remote operator for easier support.

## Incorporating SDK to your project

Before starting with the procedure below, register as a developer and make sure you have all the requirements listed below:

1. Profile and key pair required for SDK
1. Optimal Remote Operator Tool (for Windows)
1. User account (user ID and password) for using Optimal Remote Operator Tool

### 1. Checkout this git repository

When downloaded as a archiving file, expand it.

### 2. Import the SDK

#### Adding SDK to the dependent library

To add the SDK to the target application's dependent library, please add the following code to "build.gradle"

```gradle
dependencies {
    implementation files("path/to/optimal_remote.aar")
    implementation "com.squareup.okhttp3:okhttp:4.11.0"
}
```

#### Excluding x86_64 from build target

This SDK does not support environments with a 16KB page size on the x86_64 architecture.
To exclude x86_64 from the target CPU architectures, add the following code to `build.gradle`.

```groovy
android {
    defaultConfig {
        ndk {
            abiFilters 'arm64-v8a', 'armeabi-v7a'
        }
    }
}
```

##### Modify the SDK AndroidManifest.xml

The element with the SDK AndroidManifest.xml may conflict with the target application. In that case, the following edits are necessary.

In the AndroidManifest.xml file for the target application, add `xmlns:tools="http://schemas.android.com/tools"` to the `manifest` element, and `tools:replace="android:theme,android:allowBackup"` to the `application` element.

```xml
<manifest package="com.example.your_app"
          xmlns:android="http://schemas.android.com/apk/res/android"
          xmlns:tools="http://schemas.android.com/tools">

    ...

    <application
        tools:replace="android:theme,android:allowBackup"
    ...
</manifest>
```

## Tutorials for using SDK

Following describes sets of codes frequently used in apps utilizing this SDK.

### 1. Modify AndroidManifest.xml

Config use permissions of using network and microphone. And set `jp.co.optim.optimalremote.ORIAApplication` value with `android:name` attribute of application element.
`ORIASession` instance is gettable from `jp.co.optim.optimalremote.ORIAApplication` inheriting `android.app.Application` class.

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
...
  <!-- 1. For connect to operator. -->
  <uses-permission android:name="android.permission.INTERNET" />

  <!-- 2. For enabling VoIP -->
  <uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS" />
  <uses-permission android:name="android.permission.RECORD_AUDIO" />
  ...

  <!-- 3. Set android:name as the below value. -->
  <application
    android:name="jp.co.optim.optimalremote.ORIAApplication"
    ...
  >
    <!--
    4. Set android:configChanges as below value in each activity.
    If not, a dialog from SDK will be disappeared when rotating screen.
    -->
    <activity
      android:configChanges="orientation|screenSize"
      ...
    />
  </application>

</manifest>
```

### 2. Start remote assistance when clicking button

This example shows how to implement starting remote assistance when clicking button.
At first, initialize remote assistance in `onCreate` method of `MainActivity`. Next, implement a button starts remote assistance by clicking.

<details open>
<summary>Kotlin</summary>

```kotlin
// ...
// 5. Import these for using SDK.
import jp.co.optim.optimalremote.IORIASessionCallback
import jp.co.optim.optimalremote.ORIAApplication
import jp.co.optim.optimalremote.ORIASession
// ...

class MainActivity : Activity(), IORIASessionCallback, View.OnClickListener {
    // 6. Add a ORIASession member value.
    private var mSession: ORIASession? = null
    // 7. Add a Button member for starting remote assistance.
    private var mButtonHelp: Button? = null

    override fun onCreate(savedInstanceState: Bundle?) {
        // 8. Copy and paste the content of ".profile" to replace "XXXXXXXX" below:
        val PROFILE = "XXXXXXXX"
        // 9. Copy and paste the content of ".key" to replace "XXXXXXXX" below:
        val KEY = "XXXXXXXX"

        // 10. Initialize connecting to operator.
        val app = application as ORIAApplication
        try {
            app.initSession(applicationContext, PROFILE, KEY)
        } catch (e: IllegalArgumentException) {
            e.printStackTrace()
            finish()
        } catch (e: RuntimeException) {
            e.printStackTrace()
            finish()
        }

        // 11. Get an ORIASession instance.
        mSession = app.session
        // 12. Set an event listener of beginning remote assistance event and ending.
        mSession?.setSessionCallback(this, Handler(mainLooper))
        // 13. Enable VoIP (default: false)
        mSession?.setVoiceChatEnabled(true)

        // 14. Set a click event listener.
        mButtonHelp = findViewById(R.id.button_help) as Button
        mButtonHelp.setOnClickListener(this)
    }

    // 15. Start remote assistance when clicked.
    override fun onClick(v: View) {
        if (v.id == R.id.button_help) {
            mSession?.open()
        }
    }

    // Disable the button. This method will be called when starting remote assistance.
    override fun onOpen() {
        mButtonHelp?.isEnabled = false
    }

    // Enable the button. This method will be called when finishing remote assistance.
    override fun onComplete() {
        mButtonHelp?.isEnabled = true
    }

    override fun onRequestPermissionsResult(
            requestCode: Int, permissions: Array<String>, grantResults: IntArray
    ) {
        super.onRequestPermissionsResult(requestCode, permissions, grantResults)
        // 16. If VoIP is enabled, call the following method.
        mSession?.onRequestPermissionsResult(requestCode, permissions, grantResults)
    }

// ...
}
```

</details>

<details>
<summary>Java</summary>

```java
// ...

// 5. Import these for using SDK.
import jp.co.optim.optimalremote.ORIAApplication;
import jp.co.optim.optimalremote.ORIASession;
import jp.co.optim.optimalremote.IORIASessionCallback;
// ...

public class MainActivity extends Activity implements IORIASessionCallback, OnClickListener {
  // 6. Add a ORIASession member value.
    private ORIASession mSession = null;
    // 7. Add a Button member for starting remote assistance.
    private Button mButtonHelp = null;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        // 8. Copy and paste the content of ".profile" to replace "XXXXXXXX" below:
        String PROFILE = "XXXXXXXX";
        // 9. Copy and paste the content of ".key" to replace "XXXXXXXX" below:
        String KEY = "XXXXXXXX";

        // 10. Initialize connecting to operator.
        ORIAApplication app = (ORIAApplication) getApplication();
        try {
            app.initSession(getApplicationContext(), PROFILE, KEY);
        } catch (IllegalArgumentException e) {
            e.printStackTrace();
            finish();
        } catch (RuntimeException e) {
            e.printStackTrace();
            finish();
        }

        // 11. Get an ORIASession instance.
        mSession = app.getSession();
        // 12. Set an event listener of beginning remote assistance event and ending.
        mSession.setSessionCallback(this, new Handler());
        // 13. Enable VoIP (default: false)
        mSession.setVoiceChatEnabled(true);

        // 14. Set a click event listener.
        mButtonHelp = (Button) findViewById(R.id.button_help);
        mButtonHelp.setOnClickListener(this);
    }


    // 15. Start remote assistance when clicked.
    @Override
    public void onClick(View v) {
      if (v.getId() == R.id.button_help){
        mSession.open();
      }
    }

  // Disable the button. This method will be called when starting remote assistance.
  @Override
  public void onOpen() {
    mButtonHelp.setEnabled(false);
  }

  // Enable the button. This method will be called when finishing remote assistance.
  @Override
  public void onComplete() {
    mButtonHelp.setEnabled(true);
  }

  @Override
  public void onRequestPermissionsResult(
      int requestCode, String[] permissions, int[] grantResults
  ) {
      super.onRequestPermissionsResult(requestCode, permissions, grantResults);
      // 16. If VoIP is enabled, call the following method.
      mSession.onRequestPermissionsResult(requestCode, permissions, grantResults);
  }

// ...
}
```

</details>

### 3. Connecting to the Operator Tool

After building your app, run the app from the device with access to the Internet. Tap the button to display "Receipt Number". Enter this Receipt Number from Operator Tool. Operator Tool and App is connected and app screen is displayed on Operator Tool. Now you are ready to go!

This completes the tutorial for SDK. Please contact us if you experience problems connecting to the Operator Tool.

## When not using voice call feature

In the "Adding SDK to the dependent library" section above, please add the following code to `build.gradle` instead.

```groovy
dependencies {
    implementation files("path/to/optimal_remote_no_voip.aar")
    implementation "com.squareup.okhttp3:okhttp:4.11.0"
}
```
