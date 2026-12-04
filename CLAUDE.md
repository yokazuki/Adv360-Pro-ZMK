# Adv360-Pro-ZMK（個人用ファームウェア設定）

Kinesis Advantage360 Pro用ZMKファームウェアの個人fork。

## ファイル操作
- `config/` フォルダ配下のファイル（`adv360.keymap`など）の編集・作成を許可する
- `.github/workflows/` フォルダ配下のファイル（`build.yml`など）の編集・作成を許可する
- それ以外のファイルは編集しない

## レイヤー構成
- layer0 (`default_layer`, display-name="Mac"): Mac用。`Cmd+Q`はOS側でネイティブに動作するため特別な変換は不要
- layer1 (`keypad`, display-name="Windows"): Windows用。macの「Cmd+Tabで切替中にQでアプリ終了」の運指をWindowsで再現するため、`Q`をmod-morphで実装し、Alt押下時のみ`DELETE`を送るようにしている（Windows 11のAlt+Tabスイッチャー中に`Delete`でウィンドウを閉じる機能に対応）。Altキー自体（LALT/RALT）は一切変更していない
