# 作業ログ

## 完了
- Windowsレイヤー（`keypad`）の`Q`を`alt_q`（mod-morph）に変更。Alt（LALT/RALT）押下時のみ`DELETE`を送信し、Alt自体の修飾は維持（`keep-mods`）。Windows 11のAlt+Tabスイッチャー中に選択ウィンドウを閉じる操作を、macの`Cmd+Tab`→`Q`と同じ運指で再現する目的。commit `b5a32e6`で反映済み。
- Windowsレイヤーのrow3・右手側（左手のLA(F4)と対の位置、従来`&none`）に`&kp SCROLLLOCK`を追加（ユーザー自身がClique経由で適用）。Fn併用ではなく常時有効な単体キーとして実装。

- Windowsレイヤーのサムクラスタ（Ctrl/GUI配置）を再調整し、古い矛盾コメント（to_mac/to_winの説明）を修正。

- `work-only`ブランチを作成。1つ目のファイル（Clique標準テンプレート、`Base`/`Kp`/`Fn`/`Mod`）を土台に、`Base`（`display-name = "Windows"`）へWindows用設定
  （サムクラスタ、`LA(F4)`、`SCROLLLOCK`、IME切替`LG(SPACE)`、`alt_q`）を適用。`Kp`/`Fn`/`Mod`（BT_SEL含む）は変更していない。
- 根本原因を特定：このリポジトリのCIは`Build (Legacy)`（`firmware-no-clique`、ZMK Studio無効）と`Build (Clique)`（`firmware-clique`、
  左手のみ`-DCONFIG_ZMK_STUDIO=y`でZMK Studio有効）の2種類を生成する。`firmware-clique`はZMK Studio経由でClique側から書き込んだ
  設定がフラッシュの永続化領域に残り、新しいファームウェアより優先されるため、ソースを書き換えて再フラッシュしても反映されない
  （Scroll Lockが効かない件、サムクラスタのCtrl/GUIが入れ替わらない件、いずれもこれが原因）。
- `.github/workflows/build.yml`に`build-settings-reset`ジョブを追加（`-DSHIELD=settings_reset`、artifact名`firmware-settings-reset`）。
  `firmware-clique`運用を続けるため、これを一度書き込んで永続化設定をクリアしてから、`firmware-clique`を書き込み直す運用とする。
- CLAUDE.mdの編集許可範囲に`.github/workflows/`を追加。

- `build-settings-reset`ジョブの初回ビルドが失敗（`CMake Error: Invalid BOARD`）。原因は`-DZMK_CONFIG="${GITHUB_WORKSPACE}/config"`の指定漏れ。
  `adv360_left`/`adv360_right`は`config/boards/arm/adv360/`で定義された独自ボードのため、`ZMK_CONFIG`を渡さないと見つからない。
  `West Build (left/right)`に`-DZMK_CONFIG="${GITHUB_WORKSPACE}/config"`を追加して修正。

- 2回目のビルド失敗（`devicetree error: /keymap/mod: undefined node label 'macro_ver'`）。原因は「Get version data」手順の漏れ。
  `macro_ver`は`bin/get_version.sh`が生成する`config/version.dtsi`（`#include`される）で定義されるが、`build-settings-reset`ジョブに
  この手順が無かったため未生成だった。他ジョブと同じ「Get version data」手順を追加して修正。

- 3〜4回目のビルド失敗（`rgb_underglow.c:267: error: 'last_ble_state' undeclared`）。`settings_reset`シールドは意図的に`CONFIG_ZMK_BLE=n`
  にする設計（splitが再ペアリングしないようにするため、`settings_reset.conf`に明記あり）。しかしReFil/zmkフォークの`rgb_underglow.c`には、
  BLE無効時でもcentral側のLED点滅処理が無条件に`last_ble_state`（`CONFIG_ZMK_SPLIT_BLE`時のみ宣言）を参照してしまうバグがあり、
  BLEを無効化するとビルドできない（アップストリーム側のバグ、`zmk/`は外部モジュールのため`config/`からは直接修正不可）。
  `-DCONFIG_ZMK_SPLIT_BLE=y`で強制しようとしたが、これはKconfigの`choice`シンボルで`ZMK_BLE`に依存するため上書き不可（警告が出て無視される）。
  対処として`-DCONFIG_ZMK_RGB_UNDERGLOW=n`を追加し、バグのあるファイルごとコンパイル対象から外した（Settings Reset用の使い捨て
  ファームウェアなのでLED機能は不要）。

## 保留・未確認
- `extra1`〜`extra4`（status="reserved"）は無効化されたレイヤー枠。有効化すればレイヤー4〜7として使えるが、LED色はReFil/zmkファームウェア側の`LAYER_COLORS`配列で固定されており、このリポジトリの設定だけでは任意の色に変更できない。
- `build-settings-reset`ジョブの`CONFIG_ZMK_RGB_UNDERGLOW=n`修正後のビルドは未検証（これから確認）。Settings Reset自体で症状が解消するかも未確認。

## 進行中
- 会社用・自宅用でファームウェアを分ける方針。`main`は自宅用（Mac/Windows両対応）を維持し、`work-only`ブランチで会社用（Windows専用）を構築中。
