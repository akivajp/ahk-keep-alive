# ahk-keep-alive

このリポジトリには、Windowsの自動スリープを防ぐためのAutoHotkeyスクリプトが含まれています。

## ファイル

- `keep_awake.ahk` - 1分ごとにマウスを1ピクセル動かして戻す常駐スクリプト（AutoHotkey v2 対応）。
- `release/keep_awake.exe` - 上のスクリプトを Ahk2Exe でコンパイルしたもの。AutoHotkey のインストールは不要です。
- `icons/` - アイコン（SVG と ICO）。

## 要件

- Windows
- AutoHotkey v2.x（https://www.autohotkey.com/）。`release/keep_awake.exe` を使う場合は不要です。

## 使い方

1. AutoHotkey v2 をインストールします。
2. `keep_awake.ahk` をダブルクリックして実行します。

起動直後から有効です。操作は、タスクトレイのアイコンを右クリックして出るメニューで行います。

- 無効化 / 有効化: マウスの移動を止める、または再開します。
- デバッグで1回移動: 1回だけマウスを動かします（動作確認用）。
- 終了: スクリプトを終了します。

ホットキー（F8・F9・Ctrl+Alt+Q）は、既定では `keep_awake.ahk` の中でコメントアウトしてあります。使う場合はコメントを外してください。

## スタートアップ登録（オプション）

スクリプトをWindows起動時に自動で実行したい場合は、ショートカットを作成して以下のフォルダに入れてください:
`%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup`

## 注意点

- マウスが常に微小に移動するため、遠隔操作やゲームなどで影響が出る場合があります。必要に応じて無効にしてください。
- 管理者権限は不要ですが、特定の環境ではAutoHotkeyの権限により動作が制限されることがあります。

## 変更履歴

初回作成（AutoHotkey v2 対応、1分ごとに1ピクセル移動）
