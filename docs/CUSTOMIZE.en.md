# Customizing "Optimal In-App Remote SDK for Android" apps

## Remote control feature

Remote control from the remote operators is enabled by default.

With the default setting, when the remote control is requested from the operator, a dialog is displayed and asks user whether to allow remote control. According to user's choices, following actions take place.

- When "Allow" is selected
  - Operators are allowed to remotely control the device.
  - When the operator requests remote control access again, it is accepted automatically without dialog.
- When "Allow(Only once)" is selected
  - Operators are allowed to remotely control the device.
  - When the operator requests remote control access again, dialog is displayed.
- When "Deny" is selected
  - Operator is not allowed to remotely control the device.
  - When the operator requests remote control access again, dialog is displayed.

### Disabling remote control

If remote control operation from remote operators need to be disabled, call "setRemoteInputEnabled" method with "false" argument immediately after creating "ORIASession" class instance.
When the argument is set to "false", no dialog prompting for permission is displayed and no remote operation will be executed.

### Allowing remote control operation automatically without permission dialog

If remote control operation from remote operator needs to be allowed without permission dialog, call "setRemoteInputAcceptsAutomaticallyEnabled" with "true" argument immediately after creating "ORIASession" class instance. When the property is set to "true", no dialog prompting for permission is displayed and remote operation will be allowed automatically.

## Voice call feature

Voice call with remote operators is disabled by default.

When voice call with remote operators is enabled, voice call session will start when the remote operator requests for voice call.

Icon is displayed during the voice call. Tapping icon displays a menu, which provides users with following options.

- Option to output audio from the speakers (Hands free mode)
  − Option to mute the microphone

### Enabling voice call

If voice call with remote operator needs to be allowed, call "setVoiceChatEnabled" with "true" argument immediately after creating "ORIASession" class instance.

### Use not ORIAApplication class but the other class inheriting with Application class

`ORIAApplication` inheriting with `android.app.Application` has one `ORIASession` instance for controlling the instance.
However, there is a limitation that Android application contains only one `android.app.Application` instance.
SDK provides an alternative method in case using other `android.app.Application` inherit class.

The following example is using a `MyApplication` class inheriting with `android.app.Application`.

<details open>
<summary>Kotlin</summary>

```kotlin
// 1. Import these classes.
import jp.co.optim.optimalremote.IORIASessionProvider
import jp.co.optim.optimalremote.ORIASession
import jp.co.optim.optimalremote.ORIASessionProvider
import android.app.Application
import android.content.Context

// 2. Implement IORIASessionProvider.
class MyApplication : Application(), IORIASessionProvider {
    // 3. ORIASessionProvider implementation is same as ORIAApplication.
    private val mSessionProvider = ORIASessionProvider()

    ...

    override fun initSession(context: Context, profile: String, key: String) {
        // 4. Initialize connecting to operator.
        mSessionProvider.initSession(context, profile, key)
    }

    // 5. Return ORIASession instance.
    override val session: ORIASession?
        get() = mSessionProvider.session

    ...
}
```

</details>

<details>
<summary>Java</summary>

```java
// 1. Import these classes.
import jp.co.optim.optimalremote.IORIASessionProvider;
import jp.co.optim.optimalremote.ORIASession;
import jp.co.optim.optimalremote.ORIASessionProvider;
import android.app.Application;
import android.content.Context;
...

// 2. Implement IORIASessionProvider.
public class MyApplication extends Application implements IORIASessionProvider {
  // 3. ORIASessionProvider implementation is same as ORIAApplication.
  private final ORIASessionProvider mSessionProvider = new ORIASessionProvider();

  ...

  @Override
  public void initSession(Context context, String profile, String key) {
    // 4. Initialize connecting to operator.
    mSessionProvider.initSession(context, profile, key);
  }

  @Override
  public ORIASession getSession() {
    // 5. Return ORIASession instance.
    return mSessionProvider.getSession();
  }

  ...
}
```

</details>

## To capture TextureView

`TextureView` capture is unavailable by default in the SDK. To enable capture, set the `setCaptureTextureViewEnabled` method to `true`. To turn it off, set the method to `false`.
Enabling capture for `TextureView` may affect the performance of the application.
The `setCaptureTextureViewEnabled` setting cannot be changed while conducting support. Confirm the setting before calling the `open` method of the `ORIASession` object.

## Switching the display language of the SDK

To switch the language displayed in the SDK UI, update the `locale` property of the `ORIASession` object as follows.

<details open>
<summary>Kotlin</summary>

```kotlin
// Switch to English
session.locale = Locale.EN

// Switch to Japanese
session.locale = Locale.JA

// Follow the device settings
session.locale = Locale.SYSTEM
```

</details>

<details>
<summary>Java</summary>

```java
// Switch to English
session.setLocale(Locale.EN);

// Switch to Japanese
session.setLocale(Locale.JA);

// Follow the device settings
session.setLocale(Locale.SYSTEM);
```

</details>

## Customizing the SDK UI design

The images and text displayed in the SDK UI can be customized.

### Customizing images

You can customize images by adding images to your project with the specified file names.

For example, if you want to change the icon displayed during support, add your customized image to the project with the file name `res/drawable-hdpi/optimal_remote_menu.png`.

The subdirectory (the `drawable-hdpi` part) should be changed according to the pixel density. For details, please refer to the following:

- <https://developer.android.com/training/multiscreen/screendensities>

The customizable images and their corresponding file names are as follows:

| No. | Image                               | Description                                      | Default                                                           | Recommended size (scale at hdpi) |
| --- | ----------------------------------- | ------------------------------------------------ | ----------------------------------------------------------------- | -------------------------------- |
| 1   | `optimal_remote_menu.png`           | Icon displayed during screen sharing             | <img src="./img/optimal_remote_menu.png" height="32px">           | 114 px × 114 px                  |
| 2   | `optimal_remote_logo.png`           | Logo image displayed at the top of the screen    | <img src="./img/optimal_remote_logo.png" height="32px">           | 206 px × 32 px                   |
| 3   | `optimal_remote_ticket_bg.9.png`    | Background image for the receipt number          | <img src="./img/optimal_remote_ticket_bg.9.png" height="32px">    | 114 px × 90 px                   |
| 4   | `optimal_remote_speaker_loud.png`   | Speaker-on button in the screen sharing menu     | <img src="./img/optimal_remote_speaker_loud.png" height="32px">   | 144 px × 144 px                  |
| 5   | `optimal_remote_speaker_normal.png` | Speaker-off button in the screen sharing menu    | <img src="./img/optimal_remote_speaker_normal.png" height="32px"> | 144 px × 144 px                  |
| 6   | `optimal_remote_mic_on.png`         | Microphone-on button in the screen sharing menu  | <img src="./img/optimal_remote_mic_on.png" height="32px">         | 144 px × 144 px                  |
| 7   | `optimal_remote_mic_off.png`        | Microphone-off button in the screen sharing menu | <img src="./img/optimal_remote_mic_off.png" height="32px">        | 144 px × 144 px                  |
| 8   | `optimal_remote_disconnect.png`     | Disconnect button in the screen sharing menu     | <img src="./img/optimal_remote_disconnect.png" height="32px">     | 144 px × 144 px                  |
| 9   | `optimal_remote_pause.png`          | Icon displayed while screen sharing is paused    | <img src="./img/optimal_remote_pause.png" height="32px">          | 512 px × 512 px                  |

> [!WARNING]
> Only PNG images are supported.

> [!WARNING]
> If the image size greatly exceeds or falls below the recommended size, the UI layout may break.

### Customizing text

You can customize text by adding string resources to your project with the specified keys.

For example, to change the label of the disconnect button in the screen sharing menu to `DISCONNECT`, implement the following:

```xml:res/values/strings.xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string name="menu_disconnect_button_label">DISCONNECT</string>
</resources>
```

The customizable text and their corresponding keys are as follows:

| No. | Key                            | Description                                               | Default (Japanese)                                 | Default (English)                                 |
| --- | ------------------------------ | --------------------------------------------------------- | -------------------------------------------------- | ------------------------------------------------- |
| 1   | `sdp_did_reserve_indicator`    | Text displayed above the receipt number                   | `下記の受付番号を\nオペレーターにお伝えください。` | `Please tell below \nReceipt Number to operator.` |
| 2   | `lobby_button_cancel`          | Label of the button displayed below the receipt number    | `キャンセル`                                       | `Cancel`                                          |
| 3   | `menu_speaker_button_label`    | Label of the speaker button in the screen sharing menu    | `スピーカー`                                       | `Speaker`                                         |
| 4   | `menu_mute_button_label`       | Label of the microphone button in the screen sharing menu | `消音`                                             | `Mute`                                            |
| 5   | `menu_disconnect_button_label` | Label of the disconnect button in the screen sharing menu | `切断`                                             | `Disconnect`                                      |

> [!WARNING]
> If the text length greatly exceeds or falls below the default, the UI layout may break.

## Masking feature

Views that you do not want to share with the operator tool can be masked.

### Specifying tags

Specify the [android:tag](https://developer.android.com/reference/android/view/View#attr_android:tag) of the Views you do not want to share, and the target Views will be masked and displayed.

For example, to mask Views with the tags "view1" and "view2", implement the following:

<details open>
<summary>Kotlin</summary>

```kotlin
session.setMaskElements(
    listOf(
        "view1",
        "view2"
    )
)
```

</details>

<details>
<summary>Java</summary>

```java
session.setMaskElements(
    List.of(
        "view1",
        "view2"
    )
);
```

</details>

## Screen sharing pause feature

You can temporarily pause screen sharing with the operator.

Even while screen sharing is paused, the connection to the operator tool is maintained, so screen sharing can be resumed from the client tool.

To temporarily pause screen sharing with the operator, call the `pause` method of the `ORIASession` class as follows:

<details open>
<summary>Kotlin</summary>

```kotlin
session.pause()
```

</details>

<details>
<summary>Java</summary>

```java
session.pause();
```

</details>

To resume screen sharing with the operator, call the `resume` method of the `ORIASession` class as follows:

<details open>
<summary>Kotlin</summary>

```kotlin
session.resume()
```

</details>

<details>
<summary>Java</summary>

```java
session.resume();
```

</details>

## Switching the screen capture mode

With the default capture mode, the WebView context menu may appear twice during screen sharing.

To avoid this issue, call the `setGpuCaptureEnabled` method on the `ORIASession` object with `true` as the argument.

To revert to the default capture mode, pass `false`.

<details open>
<summary>Kotlin</summary>

```kotlin
// Switch to GPU capture mode
session.setGpuCaptureEnabled(true)

// Revert to the default capture mode
session.setGpuCaptureEnabled(false)
```

</details>

<details>
<summary>Java</summary>

```java
// Switch to GPU capture mode
session.setGpuCaptureEnabled(true);

// Revert to the default capture mode
session.setGpuCaptureEnabled(false);
```

</details>

> [!NOTE]
> `setGpuCaptureEnabled` is effective on Android 8 (API 26) and above. Calling it on earlier versions has no effect.

## Communicating via a proxy

The SDK can communicate via a proxy server.

By default, the SDK uses the device's proxy settings (automatic setting). To specify a proxy manually or to set credentials, call `ORIASession.applyProxy` before calling `ORIASession.open`.

> [!NOTE]
> Please refer to "[Limitations](./LIMITATIONS.en.md)" for the limitations when using a proxy.

### 1. Configure the proxy

Specify one of the following settings with the arguments of `ORIASession.applyProxy`.

| Setting           | Call                       | Description                                                                                                                 |
| ----------------- | -------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Automatic setting | `applyProxy()`             | Uses the device's proxy settings (default). If no proxy is configured on the device, connects without going through a proxy |
| Manual setting    | `applyProxy(server, port)` | Specifies the proxy host name (or IP address) and port number                                                               |

To specify the credentials as well, please refer to "[2. Use a proxy that requires authentication](#2-use-a-proxy-that-requires-authentication)".

In this example, the proxy is configured in the `onCreate` method of "[2. Start remote assistance when clicking button](../README.en.md#2-start-remote-assistance-when-clicking-button)" of the tutorial, after getting the ORIASession instance.

Each call to `applyProxy` also replaces the credentials, so do not call it every time you start remote assistance, such as when the button is clicked.

<details open>
<summary>Kotlin</summary>

```kotlin
// ...
    override fun onCreate(savedInstanceState: Bundle?) {
        // ...
        // Get an ORIASession instance.
        mSession = app.session
        // ...
        // Specify the proxy host name and port number.
        // To use the device's proxy settings (to return to the automatic setting), call applyProxy() without arguments.
        mSession?.let { session ->
            if (!session.applyProxy("proxy.example.com", 8080)) {
                // Handle the case where the proxy cannot be configured.
            }
        }
        // ...
    }
// ...
```

</details>

<details>
<summary>Java</summary>

```java
// ...
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        // ...
        // Get an ORIASession instance.
        mSession = app.getSession();
        // ...
        // Specify the proxy host name and port number.
        // To use the device's proxy settings (to return to the automatic setting), call applyProxy() without arguments.
        if (!mSession.applyProxy("proxy.example.com", 8080)) {
            // Handle the case where the proxy cannot be configured.
        }
        // ...
    }
// ...
```

</details>

Each call to `applyProxy` replaces the entire setting (including the credentials).
Calling it without arguments returns to the default state (automatic setting, no credentials).

`applyProxy` returns `true` if the setting is applied.
In the following cases, it returns `false` and the setting is not changed.
- Remote assistance is in progress
- The host name is empty, or the port number is outside the range of 1 to 65535
- The host name is in a format that the SDK does not accept (see "[Limitations](./LIMITATIONS.en.md)")
- The username or password is empty or contains characters that cannot be used (see "[Limitations](./LIMITATIONS.en.md)")

The setting applied with `applyProxy` is used from the next call to `ORIASession.open`.

### 2. Use a proxy that requires authentication

To use a proxy that requires authentication (Basic or Digest authentication), set the credentials in one of the following ways.

1. Set them before starting remote assistance
1. Set them when the proxy requests authentication

Credentials cannot be obtained from the device's proxy settings. When using a proxy that requires authentication with the automatic setting, set the credentials in one of the ways above as well.

The characters that can be used in the username and password are limited (see "[Limitations](./LIMITATIONS.en.md)"). Empty strings cannot be specified.

Credentials are kept only in the app's memory and are not saved. When the app process terminates, set the credentials again.

#### Set the credentials before starting remote assistance

Specify the username and password with the arguments of `ORIASession.applyProxy`, or set only the credentials with `ORIASession.setProxyCredential`.

<details open>
<summary>Kotlin</summary>

```kotlin
// Specify the manual setting and the credentials.
mSession?.applyProxy("proxy.example.com", 8080, "USERNAME", "PASSWORD")
// Specify the automatic setting and the credentials.
mSession?.applyProxy(username = "USERNAME", password = "PASSWORD")
// Set only the credentials.
mSession?.setProxyCredential("USERNAME", "PASSWORD")
```

</details>

<details>
<summary>Java</summary>

```java
// Specify the manual setting and the credentials.
mSession.applyProxy("proxy.example.com", 8080, "USERNAME", "PASSWORD");
// Specify the automatic setting and the credentials.
mSession.applyProxy("USERNAME", "PASSWORD");
// Set only the credentials.
mSession.setProxyCredential("USERNAME", "PASSWORD");
```

</details>

If the credentials have been set, the SDK authenticates with them when the proxy requests authentication.

> [!WARNING]
> Calling `applyProxy` replaces the credentials set with `setProxyCredential` with the username and password specified in `applyProxy`. If the username and password are not specified, the credentials set with `setProxyCredential` are cleared.
> If you use `setProxyCredential`, call it after `applyProxy`.

#### Set the credentials when the proxy requests authentication

If the proxy requests authentication (HTTP 407 Proxy Authentication Required) while no credentials have been set, or after the credentials set have been rejected, the SDK calls the `onProxyAuthRequired` method of `IORIAProxyAuthCallback`.  
Let the user enter the credentials in your app, and set them with `setProxyCredential` of the `responder` argument (`IORIAProxyAuthResponder`).  
Once they are set, the SDK resumes connecting to the operator.

The SDK does not display a screen for entering credentials. If no callback has been set with `ORIASession.setProxyAuthCallback`, the connection fails with a server error when the proxy requests authentication.

<details open>
<summary>Kotlin</summary>

```kotlin
// ...
import jp.co.optim.optimalremote.IORIAProxyAuthCallback
import jp.co.optim.optimalremote.IORIAProxyAuthResponder
// ...

class MainActivity : Activity(), IORIASessionCallback, IORIAProxyAuthCallback, View.OnClickListener {
    // ...
    override fun onCreate(savedInstanceState: Bundle?) {
        // ...
        // Set an event listener of beginning remote assistance event and ending.
        mSession?.setSessionCallback(this, Handler(mainLooper))
        // Set the callback called when the proxy requests authentication.
        mSession?.setProxyAuthCallback(this, Handler(mainLooper))
        // ...
    }

    // Called when the proxy requests authentication.
    override fun onProxyAuthRequired(responder: IORIAProxyAuthResponder) {
        // Let the user enter the username and password on your app's own screen.
        // ...
        // Setting the entered credentials makes the SDK resume connecting to the operator.
        responder.setProxyCredential(username, password)
    }

// ...
}
```

</details>

<details>
<summary>Java</summary>

```java
// ...
import jp.co.optim.optimalremote.IORIAProxyAuthCallback;
import jp.co.optim.optimalremote.IORIAProxyAuthResponder;
// ...

public class MainActivity extends Activity implements IORIASessionCallback, IORIAProxyAuthCallback, OnClickListener {
    // ...
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        // ...
        // Set an event listener of beginning remote assistance event and ending.
        mSession.setSessionCallback(this, new Handler());
        // Set the callback called when the proxy requests authentication.
        mSession.setProxyAuthCallback(this, new Handler());
        // ...
    }

    // Called when the proxy requests authentication.
    @Override
    public void onProxyAuthRequired(IORIAProxyAuthResponder responder) {
        // Let the user enter the username and password on your app's own screen.
        // ...
        // Setting the entered credentials makes the SDK resume connecting to the operator.
        responder.setProxyCredential(username, password);
    }

// ...
}
```

</details>

If `onProxyAuthRequired` is called again after the credentials have been set with `setProxyCredential`, it means that the proxy rejected the credentials set.

- `onProxyAuthRequired` is called from the handler specified with `setProxyAuthCallback`. If `null` is specified as the handler, it is called from the main thread.
- Until the credentials are set, the SDK waits while displaying the connecting screen. The user can cancel the connection from this screen.
- `setProxyCredential` is a method of `IORIAProxyAuthResponder`, which `ORIASession` also implements. `ORIASession.setProxyCredential` and `responder.setProxyCredential` behave the same, as follows.
- `setProxyCredential` returns `true` if the credentials are set. If they are empty or contain characters that cannot be used, it returns `false` and the credentials are not changed.
- The credentials set with `setProxyCredential` are also used for subsequent connections (they are kept until `applyProxy` is called).

> [!NOTE]
> `onProxyAuthRequired` is called once per authentication request.  
> If the Activity is recreated, for example by rotating the screen, keep the passed `responder` in your app and restore the screen for entering credentials.
