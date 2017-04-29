何らかの事情でMastodonインスタンスの運用をやめる場合には、インスタンスに蓄積されたトゥートやアカウントの情報を取り出して保管することもできます。

この記事は書きかけです

## 準備
インスタンスは別のホストに移動させて、同じドメインで運用を続ける場合には、DNSのレコードのTTLを小さくしておき、移動後にDNSレコードの更新内容が早く伝わるようにしておくとよいかもしれません。

移動先のインスタンスも仮のデータベースで動作確認しておくと良いかもしれません。

## インスタンスの停止
下記のコマンドでリクエストがインスタンスに届かないようにします。

```
heroku maintenance:on -a $APP_NAME
```

## DNSの更新
この段階で新しいインスタンスにDNSレコードを向けられるだろうか

## リモートへの購読停止依頼
- [ ] できる？必要ある？

## バックグラウンドのタスクの停止を待つ
```
heroku logs -t -a $APP_NAME
```
- [ ] `heroku redis:cli -a $APP_NAME`で残りのキューの数がわかるかな？

## データベースのバックアップ
https://devcenter.heroku.com/articles/heroku-postgres-import-export#export

```
heroku pg:backups:capture -a $APP_NAME
heroku pg:backups:download -a $APP_NAME
```

こうして取得したダンプファイルは下記の様なコマンドでPostgreSQLにインポートできます。

```
pg_restore --verbose --clean --no-acl --no-owner -h localhost -U myuser -d mydb latest.dump
```

## 後片付け
- Dynoのスケールダウン
- 有料add-onの廃棄