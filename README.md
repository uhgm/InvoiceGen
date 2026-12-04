# InvoiceGen（請求書かんたん作成ツール）

請求書・領収証のPDFを作るデスクトップアプリです（Windows 11 / Linux 対応）。
機械操作が苦手な方でも迷わず使えるように、UIをシンプルにし、
画面のあちこちに説明（ヘルプ）を入れてあります。WebUIは使いません。

> A simple desktop app (Tkinter + ReportLab) that generates
> Japanese-style invoice and receipt PDFs, built for a non-technical end user.
> Not intended as a general-purpose OSS project — shared here mainly
> as an update channel (see "アップデートの仕組み" below).

現在のバージョン：**v1.4**


## できること

- 宛先・請求元・品目（数量×単価で金額自動計算）・消費税・備考・振込先（複数行）を画面から入力してPDF化
- 領収証の発行、取引先の履歴、PDFのプレビュー
- 請求元プロファイル（郵便番号込み住所／事務所名／代表者名／電話番号）を右上にまとめて印字、事務所名に会社印を重ねて印字
- 請求元プロファイルの印字有無をチェックボックスで切り替え可能
- 会社印の画像や振込先などの設定は自動で記憶され、次回以降入力し直す必要なし
- 画面右上の「？使い方ヘルプ」ボタンと各入力欄のツールチップで操作をサポート
- 画面右上の「🔄 アップデート確認」ボタンで、GitHubの「Releases」から最新版を取得・適用
- 入力データ（`invoice_config.json`）はアプリのフォルダとは別の場所
  （Windows：`%APPDATA%\InvoiceGeneratorTool\`、Linux：`~/.config/InvoiceGeneratorTool/`）
  に保存されるため、このリポジトリに個人情報が混ざる事故を防いでいます


## フォルダ構成

```
InvoiceGen/
└─ invoice_app/
   ├─ invoice_generator.py          ← 起動用（PySide6が無ければ自動でインストール）
   ├─ main_window.py                ← アプリの画面（Qt / PySide6）
   ├─ app_common.py                 ← バージョン番号・設定の読み書きなどの共通部分
   ├─ pdf_builder.py                ← 請求書・領収証PDFの描画処理
   ├─ updater.py                    ← アップデート機能の実装
   ├─ requirements.txt              ← 必要なPythonパッケージ
   ├─ assets/                       ← 埋め込みフォント（BIZ UDPゴシック）とライセンス
   ├─ 01_setup.bat / 01_setup.sh    ← 初回セットアップ（Windows用 / Linux用）
   ├─ 02_start_invoice_tool.bat/.sh ← アプリ起動用（Windows用 / Linux用）
   ├─ create_shortcut.vbs/.sh       ← デスクトップショートカット作成用
   ├─ setup_guide.txt               ← エンドユーザー向けセットアップ手順（Windows）
   ├─ setup_guide_linux.txt         ← エンドユーザー向けセットアップ手順（Linux）
   ├─ make_release.py               ← 配布用ZIPを安全に作るスクリプト（開発者用）
   ├─ build_exe.bat / build_deb.sh  ← Windows用exe / Linux用.debのビルド（開発者用）
   ├─ installer.iss                 ← Windows版インストーラーの設定（Inno Setup。開発者用）
   ├─ DEVELOPER_NOTES.txt           ← 開発者向けメモ（仕組みの詳細）
   └─ RELEASE_WORKFLOW.txt          ← 開発者向け：更新を配布する手順のチェックリスト
```

配布用ZIP・インストーラー・.debはリポジトリには含めず、GitHubのReleasesページに添付しています。


## セットアップ

**Windows（かんたん）**：Releasesページから `invoice-generator-tool-windows-setup.exe` をダウンロードして開くだけです
（Pythonのインストールは不要。デスクトップにアイコンができます）。
署名していないので、初回は「WindowsによってPCが保護されました」と出ることがあります。
そのときは「詳細情報」→「実行」を押してください。

**Python版**：Releasesページから `invoice_generator_tool.zip` をダウンロードして展開し、
`setup_guide.txt`（Linuxは `setup_guide_linux.txt`）の手順に沿って進めてください
（Pythonのインストール → `01_setup.bat` を実行 → デスクトップにできたアイコンから起動、という流れです）。


## 開発者向け：アップデートの仕組み

アプリは、起動時ではなく「🔄 アップデート確認」ボタンを押したタイミングで、
GitHubの**Releases機能**の「最新のRelease」情報を確認しに行き、
添付された `invoice_generator_tool.zip` が今より新しいバージョンなら、
ダウンロードして上書きします。
Windows版（インストーラーで入れたexe）の場合は、添付された
`invoice-generator-tool-windows-setup.exe` をダウンロードし（GitHubが付けているSHA-256で確認）、
ツールを閉じて画面の質問なしで上書きインストールし、終わると自動でもう一度開きます（v1.9から）。
署名検証やロールバックなどは実装していない、素朴な仕組みです
（リポジトリへの書き込み権限を持つ人を限定する前提で運用しています）。

**個人情報の混入対策**：請求書の入力内容（振込先・会社情報など）は
`invoice_config.json` に保存されますが、これはアプリのフォルダの外
（OSの個人設定用フォルダ）に保存される設計になっており、
このリポジトリやZIPに混ざることはありません。また `make_release.py` は
配布してよいファイルだけを明示的に選んでZIPを作るので、手元にテスト用の
PDFや設定ファイルが残っていても配布ZIPには含まれません。

新しいバージョンを配布する具体的な手順は **[RELEASE_WORKFLOW.txt](./invoice_app/RELEASE_WORKFLOW.txt)**
にチェックリスト形式でまとめてあります。仕組みの詳細は
**[updater.py](./invoice_app/updater.py)** 冒頭のコメントと
**[DEVELOPER_NOTES.txt](./invoice_app/DEVELOPER_NOTES.txt)** を参照してください。

概要だけ書くと：

1. コードを直す
2. `app_common.py` の `APP_VERSION_NUM` を上げる
3. `python make_release.py` を実行して配布用ZIPを作り直す
4. GitHubの「Releases」→「Draft a new release」で新しいタグ（例：`v1.5`）を作り、
   変更点を本文に書いて、`invoice_generator_tool.zip` を添付して公開する
5. Windows版のインストーラーと Linux版の .deb は GitHub Actions が自動で作って添付する（「Actions」タブで緑になるのを確認）


## 使用技術

- Python 3 / [Qt for Python（PySide6）](https://doc.qt.io/qtforpython-6/)（GUI）
- [ReportLab](https://www.reportlab.com/)（PDF生成）
- フォントは [BIZ UDPゴシック](https://github.com/googlefonts/morisawa-biz-ud-gothic)（SIL Open Font License 1.1）を同梱・埋め込み
  （ライセンス全文は `invoice_app/assets/BIZ_UDGothic_OFL.txt`）


## 応援する

このツールが役に立ったら、応援してもらえるとうれしいです。

<a href="https://www.buymeacoffee.com/uhgm"><img src="https://img.buymeacoffee.com/button-api/?text=Buy me a pizza&emoji=🍕&slug=uhgm&button_colour=FFDD00&font_colour=000000&font_family=Bree&outline_colour=000000&coffee_colour=ffffff" /></a>


## クレジット

- 開発：ClaudeCord & uhgm
