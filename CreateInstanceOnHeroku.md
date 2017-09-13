[Heroku](https://www.heroku.com/)にクレジットカードを登録してあるアカウントを持っている場合の手順をまとめてみます。

Heroku Buttonを使う手順、または、Heroku CLIを使う手順に従ってデプロイして、必要なら追加の設定もしてください。S3の設定をしないとdynoの再起動とともにメディアファイルが消えてしまいます。継続して運用する見込みならインスタンスの存在を広く知らせる前にファイルストアの設定をしておいた方が良さそうです。なお、現在のところ[アプリケーション1つではStreaming APIは動作しません](https://github.com/tootsuite/mastodon/issues/1119)。下記のStreaming APIの有効化の項のように2つめのアプリケーションを作成することで対応できます。

# Heroku Buttonを使う
## デプロイ
https://github.com/tootsuite/documentation/blob/master/Running-Mastodon/Heroku-guide.md のHeroku Buttonを押し、
- `App Name`を希望のアプリ名に
- `S3_ENABLED`を`false`に
- `LOCAL_DOMAIN`を`<アプリ名>.herokuapp.com`に
- `SMTP_FROM_ADDRESS`を`notifications@localhost`に

変更して、Deployボタンを押す。

Manage appボタンからダッシュボードを開き、Dyno formationからConfigure Dynosをたどり、worker dynoをONにする。

## ユーザー登録
デプロイできたら、Viewボタンを押してアプリケーションを開き、自分のユーザー名、メールアドレス、パスワードを登録する。

メールアドレスの確認。(追加の設定にあるメールの設定作業をしておけば、メールを受信して確認することもできます。)

```
heroku run rails mastodon:confirm_email USER_EMAIL=<メールアドレス> -a <アプリ名>
```

[Railsコンソールを使ってユーザー登録とメールアドレスの確認をする](https://github.com/tootsuite/documentation/blob/70bddee7d301e125447630e2b387d4f4abd3d813/Running-Mastodon/Administration-guide.md#creating-users-while-registration-is-closed)こともできます

```
heroku run rails c -a $APP_NAME
account = Account.create!(username: 'ユーザー名')
user = User.create!(email: 'メールアドレス', password: 'パスワード', account: account)
user.confirm
account.save!
user.save!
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
heroku buildpacks:add https://github.com/heroku/heroku-buildpack-apt -a $APP_NAME
heroku buildpacks:add heroku/nodejs -a $APP_NAME
heroku buildpacks:add heroku/ruby -a $APP_NAME
heroku addons:create heroku-postgresql -a $APP_NAME
heroku addons:create heroku-redis -a $APP_NAME
heroku config:set SMTP_FROM_ADDRESS=notifications@localhost -a $APP_NAME
```

PapertrailかLogentriesなども付けておくとよい。

## デプロイ

コードをデプロイする。例えばv1.6.0を使うなら、

```
VERSION=v1.6.0
git clone https://github.com/tootsuite/mastodon.git
cd mastodon
heroku git:remote -a $APP_NAME
git checkout -b heroku-branch refs/tags/$VERSION
git push heroku heroku-branch:master
```

`git push`コマンドでHerokuへのコードのデプロイとHerokuでのアプリケーションのビルドが行われます。数分かかるのでしばらく待ちます。うまくいかなかった場合には端末にエラーメッセージが表示されているかもしれません。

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

Web Push notificationsを利用する場合には、下記の手順で`VAPID_PRIVATE_KEY`と`VAPID_PUBLIC_KEY`も設定する (1.5.0から):
```
heroku config:set `heroku run rake mastodon:webpush:generate_vapid_key -a $APP_NAME` -a $APP_NAME
```

## ユーザー登録
Dynoをスケールする

```
heroku ps:scale web=1 worker=1 -a $APP_NAME
```

`http://$APP_NAME.herokuapp.com`から自分のユーザー名、メールアドレス、パスワードを登録する

メールアドレスの確認。(追加の設定にあるメールの設定作業をしておけば、メールを受信して確認することもできます。)

```
heroku run rails mastodon:confirm_email USER_EMAIL=<メールアドレス> -a $APP_NAME
```

[Railsコンソールを使ってユーザー登録とメールアドレスの確認をする](https://github.com/tootsuite/documentation/blob/70bddee7d301e125447630e2b387d4f4abd3d813/Running-Mastodon/Administration-guide.md#creating-users-while-registration-is-closed)こともできます

```
heroku run rails c -a $APP_NAME
account = Account.create!(username: 'ユーザー名')
user = User.create!(email: 'メールアドレス', password: 'パスワード', account: account)
user.confirm
account.save!
user.save!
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
Mastodonはデフォルトではdynoのファイルシステムにアイコンやメディアなどのファイルを格納します。これらのファイルは1日に1度のdynoの再起動の際に消えてしまいます。

Amazon S3のバケットを作成し、そこにファイルを格納するようにします。著者はAWSについて詳しくないので下記の記述には誤りや危険な設定が含まれる可能性があります。気づいたことがあればお知らせください。

- [ ] S3のホスト名をカスタムドメインのCNAMEのターゲットにすることで、将来メディアファイルの実体を移動できるようにならないか確認する

### バケットの作成
https://aws.amazon.com/ からログインし、[AWS Management Console](https://console.aws.amazon.com/console/)に進み、AWS servicesからS3を検索し、クリックして、

- Create bucketをクリック、
- bucket nameを設定 (ファイルのダウンロード元のホスト名の一部として使われます)、
- regionを設定、
- versioning、logging、tagsを適宜設定、
- permissionはデフォルト (Ownerのみ読み書き)、

して作成する。

### IAMユーザーの作成
まずIAMユーザーに付与する権限を定義します。

https://aws.amazon.com/ からログインし、[AWS Management Console](https://console.aws.amazon.com/console/)に進み、AWS servicesからIAMを検索し、クリックして、

- Policiesをクリック、
- Create policyをクリック、
- Create Your Own Policyをクリック、
- Policy NameとDescriptionを適宜設定、Policy Documentに下記をペースト、
- Create Policyをクリック

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "s3:*",
            "Resource": [
                "arn:aws:s3:::<バケット名>",
                "arn:aws:s3:::<バケット名>/*"
            ]
        }
    ]
}
```

次にIAMユーザーを作成します。

https://aws.amazon.com/ からログインし、[AWS Management Console](https://console.aws.amazon.com/console/)に進み、AWS servicesからIAMを検索し、クリックして、

- Usersをクリック、
- Add userをクリック、
- User nameを設定、
- Programmatic accessを選択、
- Attach existing policies directlyを選択、
- 上記で作成したポリシーを検索して選択、
- Reviewをクリック、
- Create userをクリック

Access key IDとSecret access keyが表示されている状態で次に進みます。

### アプリケーションの設定
Config varを設定します。`S3_HOSTNAME`はリージョンによって異なるかもしれません。下記の例は`us-east-1`のものです。

```
$ heroku config:set S3_ENABLED=true -a $APP_NAME
$ heroku config:set S3_BUCKET=<バケット名> -a $APP_NAME
$ heroku config:set AWS_ACCESS_KEY_ID=<作成したIAMユーザーのものをペースト> -a $APP_NAME
$ heroku config:set AWS_SECRET_ACCESS_KEY=<作成したIAMユーザーのものをペースト> -a $APP_NAME
$ heroku config:set S3_REGION=<us-east-1などのリージョン名> -a $APP_NAME
$ heroku config:set S3_PROTOCOL=https -a $APP_NAME
$ heroku config:set S3_HOSTNAME=s3.amazonaws.com -a $APP_NAME
```

ここまででアイコンやメディアファイルがS3に保存されるようになったはずです。Mastodonから何かアップロードし、AWSのS3のコンソールから確認してみてください。

[Pipelines](https://devcenter.heroku.com/articles/pipelines)を使う場合には、slugをビルドするアプリケーションでは`S3_ENABLED`を`false`にしておくと、precompileされたassetはアプリケーションから、稼働中にアップロードされたファイルはS3から利用するようになります。

[Bucketterアドオン](https://elements.heroku.com/addons/bucketeer)が利用できるかもしれません。$5/月から。

## ソースコードへのリンク
(1.6.0以降)

MastodonはAGPLでライセンスされているので、利用者の求めがあればソースコードを提供する必要があります。コードにインスタンス独自の改修をしている場合には、公開レポジトリへのリンクを公開しておくと良いかもしれません。下記のようなイニシャライザを例えば`config/initializer/source.rb`として追加しておくことで、`/about`や`/about/more`で閲覧できるページ下部の「ソースコード」へのリンクが指定したものになります。

```
# frozen_string_literal: true
module Mastodon
  module Version
    module_function
    def source_base_url
      'https://github.com/ユーザー名/mastodon'
    end
  end
end
```

デプロイ時のコミットハッシュも記録しておく場合には、下記のようなrakeタスクを例えば`lib/tasks/version.rake`として置いておくことで、デプロイ中にイニシャライザを追加できます。

```
namespace :source do
  desc 'Record source version'
  task :version do
    hash = ENV['SOURCE_VERSION']  # available on Heroku while build
    if hash.blank?
      begin
        hash = `git show --pretty=%H 2>/dev/null`.strip
        # ignore the error: fatal: Not a git repository
      rescue Errno::ENOENT  # git command is not available
      end
    end
    unless hash.blank?
      hash_abb = hash[0..7]
      mastodon_version_to_s = Mastodon::Version.to_s
      File.open('config/initializers/version.rb', 'w') do |f|
        f.write <<~_TEMPLATE
          # frozen_string_literal: true
          module Mastodon
            module Version
              module_function

              def to_s
                "#{mastodon_version_to_s} at #{hash_abb}"
              end
              def source_base_url
                'https://github.com/ユーザー名/mastodon'
              end
              def source_tag
                "#{hash}"
              end
            end
          end
        _TEMPLATE
      end
    end
  end
end

task 'assets:precompile' => ['source:version']
```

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
$ heroku config:set SMTP_FROM_ADDRESS=<メールアドレス>  -a $APP_NAME
$ for v in SMTP_SERVER SMTP_PORT SMTP_LOGIN SMTP_PASSWORD; do
  heroku config:set $v=`heroku config:get MAILGUN_$v -a $APP_NAME` -a $APP_NAME
done
```

## カスタムドメインでの運用
下記のコマンドで、カスタムドメインを使ってアプリケーションにアクセスできるようになります。

```
heroku domains:add <インスタンスのFQDN> -a $APP_NAME
```

### DNSの設定

インスタンスのFQDNが、`CNAME`で、上記のコマンドで表示されたターゲット`<インスタンスのFQDN>.herokudns.com`を指すように設定する。
トップレベルドメインを使う場合には、`ANAME`あるいは`ALIAS`レコードにしてください (業者によっては利用できません)。

### HTTPSの利用

[Automated Certificate Management](https://devcenter.heroku.com/articles/automated-certificate-management)を利用する場合には、Hobby以上のdynoを利用する必要があります (dynoの稼働時間に比例した料金がかかります)

```
heroku ps:type hobby -a $APP_NAME
heroku certs:auto:enable -a $APP_NAME
```

しばらくして、下記のコマンドが`OK`を表示するようになれば、HTTPSでのアクセスが可能です。

```
heroku certs:auto -a $APP_NAME
```

下記でMastodonがHTTP経由のアクセスをHTTPSにリダイレクトします。自ドメインの設定も直しておく。

```
heroku config:set LOCAL_HTTPS=true -a $APP_NAME
heroku config:set LOCAL_DOMAIN=<インスタンスのFQDN> -a $APP_NAME
```

## Streaming APIの有効化
Mastodonではブラウザのリアルタイムに近い更新にNode.jsによって実装されているstreaming APIを利用します。上記で作成したアプリケーションではリクエストはRailsが処理しますので、streaming APIが利用できません。下記のように2つめのアプリケーションを作成してリクエストをそちらに送ることで対応できます。(ActionCableを使うようにコードを書き換えられればいいのかな？)

```
STREAMING_APP_NAME=<上記とは違う、希望のアプリ名>
heroku create $STREAMING_APP_NAME
heroku buildpacks:add heroku/nodejs -a $STREAMING_APP_NAME
heroku addons:attach $APP_NAME::DATABASE --as DATABASE -a $STREAMING_APP_NAME
heroku addons:attach $APP_NAME::REDIS --as REDIS -a $STREAMING_APP_NAME
```

`streaming/index.js`で検出されたCPU数に基づくデフォルトの並列度 7ではFree dynoの512 MBのメモリでは若干足りないようです。ここでは5まで減らしてみます:

```
heroku config:set STREAMING_CLUSTER_NUM=5 -a $STREAMING_APP_NAME
```


Mastodonのコードのうち、Procfileを下記のように書き換えて、

```
web: npm start
```

レポジトリに登録する。

```
git add Procfile
git commit -m 'Start streaming service'
```

`.profile.d/mastodon-nodejs-dataurl.sh`として下記の内容のファイル (Private Spacesでは動作しません) を作成して、

```
# Obtain info from DATABASE_URL
set -- `echo $DATABASE_URL | sed 's/[:/@]/ /g'`
export DB_USER=$2
export DB_PASS=$3
export DB_NAME=$6
export DB_HOST=$4
export DB_PORT=$5

# Obtain info from REDIS_URL
set -- `echo $REDIS_URL | sed 's/[:/@]/ /g'`
export REDIS_HOST=$4
export REDIS_PORT=$5
export REDIS_PASSWORD=$3
```

レポジトリに加える。

```
chmod +x .profile.d/mastodon-nodejs-dataurl.sh
git add .profile.d/mastodon-nodejs-dataurl.sh
git commit -m 'Obtain redis connection information from DATABASE_URL and REDIS_URL'
```

このレポジトリを新しく作ったアプリケーションにデプロイする。手元では、ブランチを作成してそこにpushし、GitHub syncでそのブランチからコードをデプロイしています。

Streaming APIに新しく作ったアプリケーションを使うように設定する。

```
heroku config:set STREAMING_API_BASE_URL=wss://$STREAMING_APP_NAME.herokuapp.com -a $APP_NAME
```

# 参考文献
- https://github.com/tootsuite/documentation/blob/master/Running-Mastodon/Heroku-guide.md
- https://github.com/tootsuite/documentation/blob/master/Running-Mastodon/Administration-guide.md
