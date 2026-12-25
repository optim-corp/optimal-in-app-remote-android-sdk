# Optimal In-App Remote SDK for Android アプリのカスタマイズ

## 遠隔操作機能

オペレーターから遠隔操作を要求された場合、既定ではそれを許可するかどうかのダイアログが表示され、ユーザーの選択結果に応じて以下のように振る舞います。

- 「許可」を選択した場合
  - オペレーターからの遠隔操作を受け入れるようになります
  - 再度遠隔操作を要求した場合、自動的に遠隔操作を受け入れます
- 「許可 (今回のみ)」を選択した場合
  - オペレーターからの遠隔操作を受け入れるようになります
  - 再度遠隔操作を要求した場合、ダイアログが表示されます
- 「拒否」を選択した場合
  - オペレーターからの遠隔操作を受け入れません
  - 再度遠隔操作を要求した場合、ダイアログが表示されます

### 遠隔操作機能を無効化する

オペレーターからの遠隔操作を無効にしたい場合、`ORIASession` クラスのインスタンスを生成した直後に `setRemoteInputEnabled` メソッドで引数に `false` を渡してください。`false` にすると、遠隔操作を許可するかどうかのダイアログは表示されず、遠隔操作も実行されません。

### 遠隔操作機能をダイアログなしで自動的に許可する

オペレーターからの遠隔操作をダイアログなしで自動的に許可したい場合、`ORIASession` クラスのインスタンスを生成した直後に `setRemoteInputAcceptsAutomaticallyEnabled` メソッドで引数を `true` を渡してください。 `true` にすると、遠隔操作を許可するかどうかのダイアログは表示されず、自動的に遠隔操作が許可されます。

## 音声通話機能

既定では、オペレーターとの音声通話が無効になっています。

オペレーターとの音声通話が有効になっている場合、オペレーターから音声通話を要求されると音声通話を開始します。

ユーザーは、オペレーターとの接続中に表示されるアイコンをタップすると開くメニューから、必要に応じて以下を調整できます。

- スピーカーから音声を出力するようにするかどうか (ハンズフリー)
  − マイクをミュートするかどうか

### 音声通話機能を有効化する

オペレーターとの音声通話を有効にしたい場合、`ORIASession` クラスのインスタンスを作成した直後に `setVoiceChatEnabled` メソッドで引数に `true` を渡してください。

### ORIAApplication クラスではなく他の Application 継承クラスを利用する

`ORIAApplication` は、 `android.app.Application` クラスを継承しているため、同じく `android.app.Application` クラスを継承したクラスを利用したい場合は、下記の方法で対応可能です。

ここでは、 `android.app.Application` クラスを継承した `MyApplication` クラスを利用する例を示します。

<details open>
<summary>Kotlin</summary>

```kotlin
// 1. SDK を利用するために、それぞれインポートします。
import jp.co.optim.optimalremote.IORIASessionProvider
import jp.co.optim.optimalremote.ORIASession
import jp.co.optim.optimalremote.ORIASessionProvider
import android.app.Application
import android.content.Context

// 2. IORIASessionProvider を実装します。
class MyApplication : Application(), IORIASessionProvider {
    // 3. ORIAApplication の実装部は ORIASessionProvider と同じため、これを利用します。
    private val mSessionProvider = ORIASessionProvider()

    ...

    override fun initSession(context: Context, profile: String, key: String) {
          // 4. オペレータとの接続準備を行います。
        mSessionProvider.initSession(context, profile, key)
    }

    // 5. ORIASession インスタンスを取得します。
    override val session: ORIASession?
        get() = mSessionProvider.session

    ...
}

```

</details>

<details>
<summary>Java</summary>

```java
// 1. SDK を利用するために、それぞれインポートします。
import jp.co.optim.optimalremote.IORIASessionProvider;
import jp.co.optim.optimalremote.ORIASession;
import jp.co.optim.optimalremote.ORIASessionProvider;
import android.app.Application;
import android.content.Context;
...

// 2. IORIASessionProvider を実装します。
public class MyApplication extends Application implements IORIASessionProvider {
  // 3. ORIAApplication の実装部は ORIASessionProvider と同じため、これを利用します。
  private final ORIASessionProvider mSessionProvider = new ORIASessionProvider();

  ...

  @Override
  public void initSession(Context context, String profile, String key) {
    // 4. オペレータとの接続準備を行います。
    mSessionProvider.initSession(context, profile, key);
  }

  @Override
  public ORIASession getSession() {
    // 5. ORIASession インスタンスを取得します。
    return mSessionProvider.getSession();
  }

  ...
}

```

</details>

## TextureView をキャプチャする

SDK は、既定値で `TextureView` のキャプチャを無効化しています。 `TextureView` のキャプチャを有効化するには、`ORIASession` オブジェクトの `setCaptureTextureViewEnabled` メソッドで引数に `true` を渡してください。
無効化するには、 `false` を渡してください。
`TextureView` のキャプチャを有効化すると、無効化した場合に比べてパフォーマンスに影響を及ぼす可能性がございます。
`setCaptureTextureViewEnabled` の設定値は、サポート中に変更できません。 `ORIASession` オブジェクトの `open` メソッドを呼び出す前に設定してください。

## SDK 表示 の言語切り替え

SDK が UI 上に表示している言語を切り替えるには以下のように`ORIASession`オブジェクトの`locale`プロパティを更新してください。

<details open>
<summary>Kotlin</summary>

```kotlin
// 英語に切り替える
session.locale = Locale.EN

// 日本語に切り替える
session.locale = Locale.JA

// 端末設定に従う
session.locale = Locale.SYSTEM
```

</details>

<details>
<summary>Java</summary>

```java
// 英語に切り替える
session.setLocale(Locale.EN);

// 日本語に切り替える
session.setLocale(Locale.JA);

// 端末設定に従う
session.setLocale(Locale.SYSTEM);
```

</details>

## SDK 表示 UI のデザインカスタマイズ

SDK が表示する UI の画像や文言はカスタマイズすることができます。

### 画像のカスタマイズ

指定のファイル名でプロジェクトに画像を追加することでカスタマイズすることができます。

例として、サポート中のアイコンを変更したい場合は`res/drawable-hdpi/optimal_remote_menu.png`というファイル名で、カスタマイズ後の画像をプロジェクトに追加してください。

各種ピクセル密度に応じてサブディレクトリ（`drawable-hdpi`の部分）は変更してください。詳細は以下をご参照ください。

- <https://developer.android.com/training/multiscreen/screendensities>

カスタマイズできる画像と対応するファイル名は以下のとおりです。

| 項番 | 画像                                | 備考                                         | デフォルト                                                        | 推奨サイズ（hdpi での倍率） |
| ---- | ----------------------------------- | -------------------------------------------- | ----------------------------------------------------------------- | --------------------------- |
| 1    | `optimal_remote_menu.png`           | 画面共有中のアイコン                         | <img src="./img/optimal_remote_menu.png" height="32px">           | 114 px × 114 px             |
| 2    | `optimal_remote_logo.png`           | 画面上部に表示されるロゴ画像                 | <img src="./img/optimal_remote_logo.png" height="32px">           | 206 px × 32 px              |
| 3    | `optimal_remote_ticket_bg.9.png`    | 受付番号の背景画像                           | <img src="./img/optimal_remote_ticket_bg.9.png" height="32px">    | 114 px × 90 px              |
| 4    | `optimal_remote_speaker_loud.png`   | 画面共有中メニューのスピーカーオン時のボタン | <img src="./img/optimal_remote_speaker_loud.png" height="32px">   | 144 px × 144 px             |
| 5    | `optimal_remote_speaker_normal.png` | 画面共有中メニューのスピーカーオフ時のボタン | <img src="./img/optimal_remote_speaker_normal.png" height="32px"> | 144 px × 144 px             |
| 6    | `optimal_remote_mic_on.png`         | 画面共有中メニューのマイクオン時のボタン     | <img src="./img/optimal_remote_mic_on.png" height="32px">         | 144 px × 144 px             |
| 7    | `optimal_remote_mic_off.png`        | 画面共有中メニューのマイクオフ時のボタン     | <img src="./img/optimal_remote_mic_off.png" height="32px">        | 144 px × 144 px             |
| 8    | `optimal_remote_disconnect.png`     | 画面共有中メニューの切断ボタン               | <img src="./img/optimal_remote_disconnect.png" height="32px">     | 144 px × 144 px             |
| 9    | `optimal_remote_pause.png`          | 画面共有一時停止中のアイコン                 | <img src="./img/optimal_remote_pause.png" height="32px">          | 512 px × 512 px             |

> [!WARNING]
> 画像は png のみ対応しております。

> [!WARNING]
> 推奨サイズを大きく超える、または大きく下回る場合は UI がレイアウト崩れする場合がございます。

### 文言のカスタマイズ

指定のキーでプロジェクトに文字列リソースを追加することでカスタマイズすることができます。

例として、 画面共有中メニューの切断ボタンの英語版のラベルを`DISCONNECT`に変更する場合を以下に示します。

```xml:res/values/strings.xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string name="menu_disconnect_button_label">DISCONNECT</string>
</resources>
```

カスタマイズできる文言と対応するキーは以下のとおりです。

| 項番 | キー                           | 備考                                         | デフォルト（日本語）                               | デフォルト（英語）                                |
| ---- | ------------------------------ | -------------------------------------------- | -------------------------------------------------- | ------------------------------------------------- |
| 1    | `sdp_did_reserve_indicator`    | 受付番号の上に表示される文言                 | `下記の受付番号を\nオペレーターにお伝えください。` | `Please tell below \nReceipt Number to operator.` |
| 2    | `lobby_button_cancel`          | 受付番号の下に表示されるボタンのラベル       | `キャンセル`                                       | `Cancel`                                          |
| 3    | `menu_speaker_button_label`    | 画面共有中メニューのスピーカーボタンのラベル | `スピーカー`                                       | `Speaker`                                         |
| 4    | `menu_mute_button_label`       | 画面共有中メニューのマイクボタンのラベル     | `消音`                                             | `Mute`                                            |
| 5    | `menu_disconnect_button_label` | 画面共有中メニューの切断ボタンのラベル       | `切断`                                             | `Disconnect`                                      |

> [!WARNING]
> デフォルトの文言の文字数を大きく超える、または大きく下回る場合は UI がレイアウト崩れする場合がございます。

## マスキング機能

オペレーターツールに共有したくない View はマスキングすることができます。

### タグの指定

共有したくない View の [android:tag](https://developer.android.com/reference/android/view/View#attr_android:tag) を指定し、対象の View をマスキングして表示します。

例として、「view1」、「view2」のタグがついた View をマスキングする場合は以下のように実装してください。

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

## 画面共有一時停止機能

オペレーターとの画面共有を一時的に停止することができます。

画面共有の停止中もオペレーターツールとの接続は継続されますので、クライアントツールから再度画面共有を開始することができます。

オペレーターとの画面共有を一時的に停止するには、以下のように `ORIASession` クラスの `pause` メソッドを呼び出してください。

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

オペレーターとの画面共有を再度開始するには、以下のように `ORIASession` クラスの `resume` メソッドを呼び出してください。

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

## 画面キャプチャモードを切り替える

既定のキャプチャモードでは、画面共有中に WebView のコンテキストメニューが二重表示される場合があります。

この問題を回避するには、`ORIASession` オブジェクトの `setGpuCaptureEnabled` メソッドで引数に `true` を渡してください。

既定のキャプチャモードに戻すには、`false` を渡してください。

<details open>
<summary>Kotlin</summary>

```kotlin
// GPU キャプチャモードに切り替える
session.setGpuCaptureEnabled(true)

// 既定のキャプチャモードに戻す
session.setGpuCaptureEnabled(false)
```

</details>

<details>
<summary>Java</summary>

```java
// GPU キャプチャモードに切り替える
session.setGpuCaptureEnabled(true);

// 既定のキャプチャモードに戻す
session.setGpuCaptureEnabled(false);
```

</details>

> [!NOTE]
> `setGpuCaptureEnabled` は Android 8（API 26）以上で有効です。それ以前のバージョンで呼び出した場合は無視されます。

## プロキシ経由で通信する

SDK の通信をプロキシサーバー経由で行うことができます。

既定では、端末のプロキシ設定を使用します（自動設定）。プロキシを手動で指定する場合や、認証情報を設定する場合は、`ORIASession.open` を呼ぶ前に `ORIASession.applyProxy` を呼んでください。

> [!NOTE]
> プロキシを利用する場合の制約事項は「[制約事項](./LIMITATIONS.md)」をご参照ください。

### 1. プロキシを設定する

`ORIASession.applyProxy` の引数で、以下のいずれかの設定を指定します。

| 設定     | 呼び出し方                 | 内容                                                                                                           |
| -------- | -------------------------- | -------------------------------------------------------------------------------------------------------------- |
| 自動設定 | `applyProxy()`             | 端末のプロキシ設定を使用します（既定）。端末にプロキシが設定されていない場合は、プロキシを経由せずに接続します |
| 手動設定 | `applyProxy(server, port)` | プロキシのホスト名（または IP アドレス）とポート番号を指定します                                               |

認証情報もあわせて指定する場合は、「[2. 認証付きプロキシを使用する](#2-認証付きプロキシを使用する)」をご参照ください。

ここでは例として、チュートリアルの「[2. ボタンをクリックするオペレーターとの接続を開始させます](../README.md#2-ボタンをクリックするオペレーターとの接続を開始させます)」の `onCreate` メソッドで、ORIASession インスタンスを取得した後にプロキシを設定します。

`applyProxy` は呼び出すたびに認証情報も置き換えるため、ボタンのクリック時など、接続のたびに呼び出さないでください。

<details open>
<summary>Kotlin</summary>

```kotlin
// ...
    override fun onCreate(savedInstanceState: Bundle?) {
        // ...
        // ORIASession インスタンスを取得します。
        mSession = app.session
        // ...
        // プロキシのホスト名とポート番号を指定します。
        // 端末のプロキシ設定を使用する（自動設定に戻す）場合は、引数なしで applyProxy() を呼び出します。
        mSession?.let { session ->
            if (!session.applyProxy("proxy.example.com", 8080)) {
                // 設定できなかった場合の処理を行います。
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
        // ORIASession インスタンスを取得します。
        mSession = app.getSession();
        // ...
        // プロキシのホスト名とポート番号を指定します。
        // 端末のプロキシ設定を使用する（自動設定に戻す）場合は、引数なしで applyProxy() を呼び出します。
        if (!mSession.applyProxy("proxy.example.com", 8080)) {
            // 設定できなかった場合の処理を行います。
        }
        // ...
    }
// ...
```

</details>

`applyProxy` は、呼び出すたびに設定全体（認証情報を含む）を置き換えます。
引数なしで呼び出すと、既定の状態（自動設定、認証情報なし）に戻ります。

`applyProxy` は、設定できた場合に `true` を返します。
以下の場合は `false` を返し、設定は変更されません。
- オペレーターとの接続中
- ホスト名が空、またはポート番号が 1 〜 65535 の範囲外
- SDK が受け付けられない形式のホスト名（「[制約事項](./LIMITATIONS.md)」を参照）
- ユーザー名またはパスワードが空の場合、または使えない文字を含む場合（「[制約事項](./LIMITATIONS.md)」を参照）

`applyProxy` で設定した内容は、次に `ORIASession.open` を呼んだときから使用されます。

### 2. 認証付きプロキシを使用する

認証付きプロキシ（Basic 認証・Digest 認証）を使用する場合は、以下のいずれかの方法で認証情報を設定します。

1. オペレーターとの接続を開始する前に設定する
1. プロキシから認証を求められたときに設定する

端末のプロキシ設定から認証情報は取得できません。自動設定で認証付きプロキシを使用する場合も、いずれかの方法で認証情報を設定してください。

ユーザー名とパスワードに使える文字には制限があります（「[制約事項](./LIMITATIONS.md)」を参照）。空の文字列は指定できません。

認証情報はアプリのメモリ上にのみ保持され、保存されません。アプリのプロセスが終了した場合は、認証情報を設定し直してください。

#### オペレーターとの接続を開始する前に設定する

`ORIASession.applyProxy` の引数でユーザー名とパスワードを指定するか、`ORIASession.setProxyCredential` で認証情報だけを設定します。

<details open>
<summary>Kotlin</summary>

```kotlin
// 手動設定と認証情報を指定します。
mSession?.applyProxy("proxy.example.com", 8080, "USERNAME", "PASSWORD")
// 自動設定と認証情報を指定します。
mSession?.applyProxy(username = "USERNAME", password = "PASSWORD")
// 認証情報だけを設定します。
mSession?.setProxyCredential("USERNAME", "PASSWORD")
```

</details>

<details>
<summary>Java</summary>

```java
// 手動設定と認証情報を指定します。
mSession.applyProxy("proxy.example.com", 8080, "USERNAME", "PASSWORD");
// 自動設定と認証情報を指定します。
mSession.applyProxy("USERNAME", "PASSWORD");
// 認証情報だけを設定します。
mSession.setProxyCredential("USERNAME", "PASSWORD");
```

</details>

認証情報を設定済みの場合、SDK はプロキシから認証を求められると、設定済みの認証情報で認証します。

> [!WARNING]
> `applyProxy` を呼ぶと、`setProxyCredential` で設定した認証情報は、`applyProxy` に指定したユーザー名とパスワードに置き換えられます。ユーザー名とパスワードを指定していない場合は、`setProxyCredential` で設定した認証情報が消去されます。
> `setProxyCredential` を使う場合は、`applyProxy` の後に呼んでください。

#### プロキシから認証を求められたときに設定する

認証情報を設定していない状態、または設定した認証情報が拒否された状態で、プロキシから認証を求められた（HTTP 407 Proxy Authentication Required）場合、SDK は `IORIAProxyAuthCallback` の `onProxyAuthRequired` メソッドを呼び出します。  
アプリでユーザーに認証情報を入力してもらい、引数の `responder`（`IORIAProxyAuthResponder`）の `setProxyCredential` で設定してください。  
設定すると、SDK はオペレーターとの接続を再開します。

SDK は、認証情報を入力する画面を表示しません。`ORIASession.setProxyAuthCallback` でコールバックを設定していない場合、プロキシから認証を求められると、接続はサーバーエラーで失敗します。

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
        // 接続の開始イベントと終了イベントのイベントリスナーを設定します。
        mSession?.setSessionCallback(this, Handler(mainLooper))
        // プロキシから認証を求められたときのコールバックを設定します。
        mSession?.setProxyAuthCallback(this, Handler(mainLooper))
        // ...
    }

    // プロキシから認証を求められたときに呼び出されます。
    override fun onProxyAuthRequired(responder: IORIAProxyAuthResponder) {
        // アプリ独自の画面でユーザー名とパスワードを入力してもらいます。
        // ...
        // 入力された認証情報を設定すると、SDK がオペレーターとの接続を再開します。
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
        // 接続の開始イベントと終了イベントのイベントリスナーを設定します。
        mSession.setSessionCallback(this, new Handler());
        // プロキシから認証を求められたときのコールバックを設定します。
        mSession.setProxyAuthCallback(this, new Handler());
        // ...
    }

    // プロキシから認証を求められたときに呼び出されます。
    @Override
    public void onProxyAuthRequired(IORIAProxyAuthResponder responder) {
        // アプリ独自の画面でユーザー名とパスワードを入力してもらいます。
        // ...
        // 入力された認証情報を設定すると、SDK がオペレーターとの接続を再開します。
        responder.setProxyCredential(username, password);
    }

// ...
}
```

</details>

`setProxyCredential` で認証情報を設定した後に、再び `onProxyAuthRequired` が呼び出された場合は、設定した認証情報がプロキシに拒否されたことを表します。

- `onProxyAuthRequired` は、`setProxyAuthCallback` で指定したハンドラーから呼び出されます。ハンドラーに `null` を指定した場合は、メインスレッドから呼び出されます。
- 認証情報を設定するまで、SDK は接続中の画面を表示したまま待機します。ユーザーはこの画面から接続をキャンセルできます。
- `setProxyCredential` は `IORIAProxyAuthResponder` のメソッドで、`ORIASession` も `IORIAProxyAuthResponder` を実装しています。`ORIASession.setProxyCredential` と `responder.setProxyCredential` は、以下のとおり同じように動作します。
- `setProxyCredential` は、設定できた場合に `true` を返します。空の場合、または使えない文字を含む場合は `false` を返し、認証情報は変更されません。
- `setProxyCredential` で設定した認証情報は、次回以降の接続にも使用されます（`applyProxy` を呼ぶまで保持されます）。

> [!NOTE]
> `onProxyAuthRequired` は、1 回の認証要求につき、1 回呼び出されます。  
> 画面の回転などで Activity が再生成される場合は、渡された `responder` をアプリで保持し、認証情報の入力画面を復元してください。
