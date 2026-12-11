# テンポチェンジャー 作業ルール（常に適用）

- 作業前にリポジトリ直下の AGENTS.md を読むこと。仕様・構成・音声処理の注意点はすべてそこにある
- 返答・説明・コメント・UI文言は日本語で
- index.html の1ファイル構成を維持し、ビルドツール・外部CDN・npm依存を追加しない（オフライン動作のため）
- 埋め込みライブラリ（lame-lib / soundtouch-lib）は改変しない
- computeSpeed / wsolaStretch / processAllEdits は Worker に toString() で転写されるので、外側の変数を参照しない
- 音程は絶対に変えない。繋ぎ目対策（CONTEXT・XF・preIn）を消さない
- alert/confirm は使わず showToast() を使う
- 変更後はスマホ幅で動作確認し、AGENTS.md の「変更したら最低限ここを確認」を実施する
