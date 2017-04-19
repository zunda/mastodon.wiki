# Heroku Buttonを使う
## デプロイ
https://github.com/tootsuite/documentation/blob/master/Running-Mastodon/Heroku-guide.md のHeroku Buttonを押し、
- `App Name`を希望のアプリ名に
- `S3_ENABLED`を`false`に
- `LOCAL_DOMAIN`を`<アプリ名>.herokuapp.com`に

変更して、Deployボタンを押す。

Manaeg appボタンからダッシュボードを開き、Dyno formationからConfigure Dynosをたどり、worker dynoをONにする。

## ユーザー登録
デプロイできたら、Viewボタンを押してアプリケーションを開き、自分のユーザー名、メールアドレス、パスワードを登録する。

メールアドレスの確認。下記、メールの設定作業をしておけば、メールを受信して確認することもできます。

```
heroku run rails mastodon:confirm_email USER_EMAIL=<メールアドレス> -a <アプリ名>
```

自分を管理者にする

```
heroku run rails mastodon:make_admin USERNAME=<ユーザー名> -a <アプリ名>
```

ここまででMastodonを使ってみることができるはずです。アップロードされたファイルはDynoの再起動で消えちゃうので注意。

# Heroku CLIを使う
## Herokuアプリの準備

```
APP_NAME=<希望のアプリ名>
heroku create $APP_NAME
heroku buildpacks:add heroku/nodejs -a $APP_NAME
heroku buildpacks:add heroku/ruby -a $APP_NAME
heroku addons:create heroku-postgresql -a $APP_NAME
heroku addons:create heroku-redis -a $APP_NAME
```

PapertrailかLogentriesなども付けておくとよい。

## デプロイ

コードをデプロイする。例えば、

```
git clone https://github.com/tootsuite/mastodon.git
cd mastodon
heroku git:remote -a $APP_NAME
git push heroku master
```

データベースのマイグレーション

```
heroku run rails db:migrate -a $APP_NAME
heroku run rails db:seed -a $APP_NAME
```

アプリケーションの設定

```
heroku config:set HEROKU=true -a $APP_NAME
heroku config:set LOCAL_DOMAIN=$APP_NAME.herokuapp.com -a $APP_NAME
heroku config:set PAPERCLIP_SECRET=`heroku run rails secret -a $APP_NAME` -a $APP_NAME
heroku config:set SECRET_KEY_BASE=`heroku run rails secret -a $APP_NAME` -a $APP_NAME
heroku config:set OTP_SECRET=`heroku run rails secret -a $APP_NAME` -a $APP_NAME
```

- [ ] シークレットのもっと良い取得方法

## ユーザー登録
Dynoをスケールする

```
heroku ps:scale web=1 worker=1 -a $APP_NAME
```

`http://$APP_NAME.herokuapp.com`から自分のユーザー名、メールアドレス、パスワードを登録する

メールアドレスの確認。下記、メールの設定作業をしておけば、メールを受信して確認することもできます。

```
heroku run rails mastodon:confirm_email USER_EMAIL=<メールアドレス> -a $APP_NAME
```

自分を管理者にする

```
heroku run rails mastodon:make_admin USERNAME=<ユーザー名> -a $APP_NAME
```

ここまででMastodonを使ってみることができるはずです。アップロードされたファイルはDynoの再起動で消えちゃうので注意。

# うまくいかない時は
アプリケーションのログを見ながらアクセスしてみる

```
heroku logs -t -a $APP_NAME
```

# 追加の設定
## ファイルストアの設定
- [ ] S3の設定方法

## メールの設定
`rails mastodon:confirm_email`コマンドを使う場合にはこの作業は不要です。

ここではMailgunを使ってみています。

```
heroku addons:create mailgun -a $APP_NAME
heroku addons:open mailgun -a $APP_NAME
```

電話番号を入力してアカウントを認証してもらい、一番下のAuthorized RecipientsにMastodonのユーザー登録に利用するメールアドレスを追加し、ベリファイしておく。

Config varを設定する

```
$ heroku config:set SMTP_FROM_ADDRESS=<メールアドレス>
$ for v in SMTP_SERVER SMTP_PORT SMTP_LOGIN SMTP_PASSWORD; do
  heroku config:set $v=`heroku config:get MAILGUN_$v`
done
```

# 参考文献
- https://github.com/tootsuite/documentation/blob/master/Running-Mastodon/Heroku-guide.md
- https://github.com/tootsuite/documentation/blob/master/Running-Mastodon/Administration-guide.md