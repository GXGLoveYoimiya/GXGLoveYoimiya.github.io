> プロジェクト：[GXGLoveYoimiya/MultiAssistant](https://github.com/GXGLoveYoimiya/MultiAssistant)

## 作った理由

Android では、デフォルトの音声アシスタントは一度に 1 つしか設定できません。デフォルトを別のアプリに変えると Google アプリは Hey Google の待ち受けをやめ、私のスマホでは画面オフでも Hey Google が止まります。さらに私が使っている xiaomi.eu（グローバル版 HyperOS）は Super XiaoAi に対応しておらず、インストール、音声起動、画面認識、囲んで検索がどれもうまく動きません。Multi Assistant は、これらの音声アシスタントを同時に使えるようにする LSPosed モジュールです。

各機能には個別のスイッチがあり、初期状態ではすべてオフです。必要なものだけ有効にしてください。

## 機能

### 一般

- **Hey Google を常時有効**：デフォルトの音声アシスタントを別のアプリにしても Hey Google を使えます。再起動後に有効になります。
- **画面オフで Hey Google**：公式の音声起動に非対応な端末では画面オフ時に Hey Google が止まります。有効にすると画面オフでも起動できます。Google アプリの再起動後に有効になります。

### HyperOS

- **Super XiaoAi を修復**：グローバル版で署名の競合によりインストールできない問題や、起動・画面認識・囲んで検索の不具合を解消します。再起動後に有効になります。
- **Hey Google と共存**：一部の Xiaomi 端末では Hey Google を有効にすると Super XiaoAi の音声起動が使えなくなります。有効にすると両方を同時に使えます。付属の KernelSU/Magisk モジュールが必要で、再起動後に有効になります。

### その他

- ホームにモジュールの状態、デフォルトの音声アシスタント、関連アプリのバージョンを表示し、右上のボタンで Google アプリを再起動できます。表示言語は 11 言語に対応し、設定ページから手動でアップデートを確認できます。

## 要件

- Android 12 以降、root 化済み、LSPosed 導入済み
- Google アプリ（17.82 で動作確認）
- HyperOS の機能：Super XiaoAi と Super XiaoAi 音声起動を各自でインストール（Super XiaoAi 7.13.40 で動作確認）。「Hey Google と共存」には KernelSU または Magisk も必要で、Qualcomm チップ搭載の端末でのみ有効です

## ダウンロード

[Releases](https://github.com/GXGLoveYoimiya/MultiAssistant/releases) から APK をダウンロードし、LSPosed で有効にします（スコープは自動でチェックされます）。「Hey Google と共存」を使う場合は、付属モジュールもダウンロードして KernelSU または Magisk でインストールします。必要な機能をオンにしたら、各スイッチの説明に従って端末または Google アプリを再起動してください。

起動直後に Google アプリが自分で待ち受けを始めないことがあるため、モジュールが音声プロセスを自動で再起動します。起動後 1〜2 分ほどで使えるようになります。

データは一切収集しません。設定ページで「アップデートを確認」をタップしたときだけ GitHub に接続します。
