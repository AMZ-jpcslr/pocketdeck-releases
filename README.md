# PocketDeck(ベータ版)

スマホのブラウザで QR コードを読むだけで、スマホが Windows PC のショートカットパッドになる常駐アプリです。スマホへのアプリのインストールも、アカウント登録もいりません。

- **配布ページ(使い方・よくある質問)**: https://amz-jpcslr.github.io/pocketdeck-releases/
- **ダウンロード**: [最新版の pocketdeck.exe](https://github.com/AMZ-jpcslr/pocketdeck-releases/releases/latest/download/pocketdeck.exe)([リリース一覧](https://github.com/AMZ-jpcslr/pocketdeck-releases/releases))

このリポジトリには、配布ページと配布用の exe だけを置いています。ソースコードは公開していません。

## 動作環境

- Windows 10 / 11(64 bit)
- iPhone / iPad の Safari、Android の Chrome など
- PC とスマホが同じ Wi-Fi につながっていること

## はじめに知っておいてほしいこと

- ベータ版はコード署名をしていないため、初回起動時に「Windows によって PC が保護されました」と表示されます。「詳細情報」→「実行」で起動できます。
- ダウンロードした exe は、リリースに添付の `SHA256SUMS.txt` と照合できます(PowerShell で `Get-FileHash .\pocketdeck.exe -Algorithm SHA256`)。
- インターネット上のサーバーとは通信しません。通信は同じ LAN のスマホと PC の間だけです。

不具合の報告や感想は、ハッシュタグ #PocketDeck を付けて X に投稿するか、[@MIKUPro_Love](https://x.com/MIKUPro_Love) までお寄せください。配布ページの「X で感想を投稿する」ボタンから、下書き入りの投稿画面を開けます。
