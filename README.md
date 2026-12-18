# Amazon Athena Viewer for VSCode

## Description

エディタの内容をもとに、Amazon Athena にクエリを投げ、結果を CSV で取得するアドオンです。  
`.aws/config` に基づいたスイッチロールと MFA 認証にも対応しています。

## Usage

### Install

- [Releases](https://github.com/slpwalks/vscode-athena-viewer/releases) より、.vsix ファイルのダウンロードを行なってください。
- 拡張機能右上のメニューより、VSIX からのインストールを選択し、上記ファイルを選択してください。

### Configuration (初回のみ)

- コマンドパレット（Ctrl+Shift+P、macOS は Cmd+Shift+P）から、次のコマンドを順に実行してください。
  1. Amazon Athena: Switch Profile
  2. Amazon Athena: Switch Region
  3. Amazon Athena: Change Workgroup
- VS Code を日本語表示にしている場合は、「プロファイルを切り替える」「リージョンを切り替える」「ワークグループを変更する」と表示されます。

### Run

- SQL ファイルを開くか、もしくはエディタの言語モードを SQL にしてください。
- コマンドパレット（Ctrl+Shift+P、macOS は Cmd+Shift+P）から、Amazon Athena: Run SQL を実行してください。

## Author

Ryo Koizumi `<koizumiryo@gmail.ne.jp>`
