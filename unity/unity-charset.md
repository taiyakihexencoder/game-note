# Unityの開発用文字コード

## Unityの文字コード

Unityの文字コードは、デフォルトではおそらくVisual Studioの設定かWindowsの設定が優先され、Shift-JISやUTF-8(BOMなし)が設定されやすい。

文字コードをUTF-8(BOMつき)にしないと、Unity Editor上で文字化けする。

&nbsp;

## 文字コードを変更する

プロジェクトルート(slnファイルがある階層)に`.editorconfig`ファイルを作成する。

**.editorconfig**
```
root = true

[*.cs]
charset = utf-8-bom
indent_size = 4
indent_style = tab
```