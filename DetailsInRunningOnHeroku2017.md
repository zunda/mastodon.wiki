# Herokuでの運用について細かいことごちゃごちゃ書くよ

> [Master職人の朝は早い。](https://mastodon.zunda.ninja/@zundan/96676)
>
> 彼がgitコマンドを起動するのはドイツに居る開発者が遅れてやってきた眠気に従い始める頃だ。「毎日この時間になるといくつかmerge commitが届いてるものなんですよ」職人はほほえみつつ、upstream/masterからfetchしたcommitたちをmasterに迎え入れる。「ええ、スムースなもんですよね」職人はおもむろに本番用のブランチを取り出しmasterをmergeする。「うちのブランチはできるだけupstreamから離れないようにしてますので」 conflictもなくmergeされていく更新内容。
>
> 「中身の確認？そんなものは壊れてからやればいいんだよ」Master職人はそういいながら実行環境にmergeした内容をpushしていく。「ほら、だいたい動くんだよ。これでてきとーにtootを」
>
> Master職人の手が止まる。

というわけで、ぼっちインスタンス https://mastodon.zunda.ninja/ をHerokuで運用して気づいたあれこれを記しておきます。Herokuでの、より一般的なインスタンスの運用については https://github.com/zunda/mastodon/wiki にまとめてありますので参照してみてください。

この記事は[Mastodon Advent Calendar 2017](https://adventar.org/calendars/2178)の12月12日分です。11日分はabcangさんの『[Mastodonのエラー情報をErrbitで収集してみる](https://qiita.com/abcang/items/d07688d70d48661f22b9)』でした。13日分はぜま✅クラゲ丼鯖缶さんの『[マストドンで学術インスタンスみたいなものをやろうとしたらわりと異端だった](https://kurage.cc/advent2017/)』です。

## Config varで挙動を調整
Mastodonはweb (Puma)、worker (Sidekiq)それぞれ1 dynoを割り当てるようにコードが書かれていますが、Herokuでは、CPU負荷よりもメモリが主な制限になっているようです。Pumaのプロセスあたりのスレッド数を減らして、PumaとSidekiqをメモリ512MBのdyno 1台に詰め込んで運用しています。

アプリケーションのコードを変更した場合には、Herokuへのコードのプッシュ (`git push heroku master`や[GitHub Integration](https://devcenter.heroku.com/articles/github-integration)など)によってアプリケーションのビルド(依存パッケージのインストールやアセットのプリコンパイル)やデータベースのマイグレーションが実行されます。プロセス数やスレッド数の調整の時には待ってられない！というわけで、Dynoの再起動で変更できるconfig varに設定しておきます。

[Stream API用のDyno](CreateInstanceOnHeroku#streaming-api%E3%81%AE%E6%9C%89%E5%8A%B9%E5%8C%96)はタイムラインを眺めている時のみ必要なので、Free dynoでオートスケールもどきしてみます。同じコードをデプロイして、`RUN_STREAMING` config varで動作を分けます。

### 起動するプロセス
というわけで`Procfile`:

```
web: if [ "$RUN_STREAMING" != "true" ]; then BIND=0.0.0.0 puma -C config/puma.rb & fi; if [ "$RUN_WORKER" == "true" ]; then sidekiq -c ${SIDEKIQ_THREADS:-5} & fi; if [ "$RUN_STREAMING" == "true" ]; then BIND=0.0.0.0 node ./streaming & fi; wait -n; kill -SIGTERM -$$; wait
worker: sidekiq -c ${SIDEKIQ_THREADS:-5}
release: if [ "$RUN_STREAMING" != "true" ]; then rake db:migrate; else echo Not migrating on this app; fi
```

`web` dynoでどのプロセスを走らせるか、下記のconfig varで決められるようにしてあります。Herokuではリクエストはポート80か443でしか受けられないので、ストリーミングサーバ(`npm start`)は別のアプリケーションの`web` dynoで走らせます。

- `RUN_STREAMING`: `true`のときはこのアプリケーションでは`npm start`します。そうではない場合には`puma`を走らせます
- `RUN_WORKER`: `true`のときはweb dynoで`sidekiq`も起動します

`puma`や`sidekiq`をバックグラウンドで起動しておき、いずれかのプロセスが停止してしまった場合には`wait -n`から`kill`に制御が進みすべてのプロセスに`SIGTERM`を送ることでdynoを再起動します。

`worker` dynoではいつでも`sidekiq`を走らせます。必要な時だけスケールアップします。

`release` dynoではデプロイのときに`rake db:migrate`を走らせます。`RUN_STREAMING`が`true`になっているアプリでは何もしません。

`.profile`として下記を書いておき、シェルがdynoのメインプロセスになった場合、`SIGTERM`によってdynoが即座に停止してしまわないようにします。

### プロセス数とスレッド数
プロセス数とスレッド数の設定は、`Procfile`でコマンドラインオプションとして伝えているものと、アプリケーションのコードで受けているものがあります。`STREAMING_CLUSTER_NUM`はストリーミング用のアプリケーションに設定してあります。

| 項目 | 設定ファイル | config var | 内容 |
|---|---|---|--:|
| Puma worker(プロセス)数 | ` config/puma.rb` | `WEB_CONCURRENCY` | 1 |
| Puma スレッド数 | ` config/puma.rb` | `MAX_THREADS` | 3 |
| Pumaからのデータベース接続数 | `config/database.yml` | `DB_POOL` | 6 |
| Sidekiq スレッド数 | `Procfile`で`sidekiq -c ${SIDEKIQ_THREADS:-5}` | `SIDEKIQ_THREADS` | 1 |
| npm worker数 | `streaming/index.js` | `STREAMING_CLUSTER_NUM` | 3 |

### rack-timeout
`DB_POOL`は、`MAX_THREADS`の2倍にしてあります。rack-timeoutがタイムアウトを検出した時に、コネクションプールを行方不明にしちゃうことがあるので、予備を用意してあります。rack-timeoutのタイムアウトも長めにしてコネクションプールが行方不明になりにくくしてます。

`config/initializers/timeout.rb`:

```
Rack::Timeout::Logger.disable
Rack::Timeout.service_timeout = false

if Rails.env.production?
  Rack::Timeout.service_timeout = ENV.fetch('SERVICE_TIMEOUT') { 90 }.to_i
  Rack::Timeout.wait_timeout = ENV.fetch('WAIT_TIMEOUT') { 30 }.to_i
  Rack::Timeout.wait_overtime = ENV.fetch('WAIT_OVERTIME') { 60 }.to_i
end
```

現在は、下記で、1日に1度の再起動までコネクションプールを使い切ることもなく、そこそこ安定して動いてくれてます。データベース安くて遅いし、長めに。

| config var | 内容 |
|---|--:|
| `SERVICE_TIMEOUT` | 180 |
| `WAIT_TIMEOUT` | 150 |

### ImageMagickの使用メモリ
メトリクスを眺めていると時々dynoのメモリの使用量にスパイクが乗ります。ログを眺めてるとPaperclipがImageMagickのコマンドを実行している時に対応しているもよう。レスポンス時間やCPU負荷には影響は少ないようです。放っておこう。

![](https://zundan-mastodon.s3.amazonaws.com/media_attachments/files/000/048/104/original/a7018b35fc5fb7ce.png)

しかーし。HerokuのCommon Runtimeではメモリをあまり多く使いすぎると[R15 - Memory quota vastly exceeded](https://devcenter.heroku.com/articles/error-codes#r15-memory-quota-vastly-exceeded)エラーが記録されてdynoが停止されます。Matodonだと受け取るメディアファイルの大きさによって時折このエラーが記録されてしまいます。[valgrindで試してみたところ](https://gist.github.com/zunda/ad0f7eed03b7ebbee7a365fd74870118)だいたい`MAGICK_MEMORY_LIMIT` (バイト)で指定したメモリ量まで使うようになるようす。

512MBのメモリと同じくらいはスワップにつっこめるように見えるので、2枚同時に大きいメディアファイルが来ても生きていけるように、256MBくらいに制限してみます。

```
heroku config:set MAGICK_MEMORY_LIMIT=268435456
```

それでもR15が出る時は出る。

## Fetch rebase merge push
### デプロイ
コードの更新には[Heroku Pipelines](https://devcenter.heroku.com/articles/pipelines)を使うと楽です。Staging段に試験用のアプリケーションを置いておき、GitHubのレポジトリをPipelineに連携しておいて、インスタンス用のブランチにpushがあった場合にビルドが走るように設定しておきます。

更新されたコードのマージは手元でおこないます。`bundle install`等は手元ではおこなわないので、`git`だけ動くようにしておきます。

#### 最初の準備
`origin`リモートが自分のレポジトリ、`upstream`リモートが`tootsuite/mastodon`のワーキングコピーを用意します。

```
git clone git@github.com:ユーザー名/mastodon.git
cd mastodon
git remote add upstream https://github.com/tootsuite/mastodon.git
git checkout -b インスタンス用のブランチ
git push -u origin インスタンス用のブランチ
```

#### 改造する
インスタンス用のブランチに変更点をコミットします。動作試験のためには`bundle install`できる環境が必要ですね。

```
git checkout インスタンス用のブランチ
vi いじるファイル
git add いじるファイル -m 'いじった理由'
git commit
```

[Release Phase](https://devcenter.heroku.com/articles/release-phase)でデータベースのマイグレーションが走るようにしておくと便利です。`Procfile`に下記のような行を加えておきます。

```
release: rake db:migrate
```

ストリーミング用のアプリも作る場合は例えば上に書いたようにストリーミング用のアプリではマイグレーションが走らないようにしておきます。

#### マージ、プッシュ、ビルド
まじマージ。更新内容をざっと確認してから、自分のレポジトリの`master`ブランチは`upstream`リモートに合わせておきます。

```
git fetch upstream
git log upstream/master...master
git checkout master
git rebase upstream/master
git push
git checkout インスタンス用のブランチ
git merge master
```

コンフリクトがあった場合にはがんばって解消します。`git add ファイル名`して`git commit`。

マージできたら自分のレポジトリにプッシュします。Heroku Pipelinesがビルドを始めてくれます。

```
git push
```

ビルドとマイグレーションを眺める。

```
heroku builds:output -a ステージングのアプリ名; heroku logs -t -a ステージングのアプリ名
```

ステージングのアプリをちょっと使ってみる。うまくいったら、本番のアプリケーションにslugをプロモートして、マイグレーションと再起動を眺める。

```
heroku pipelines:promote -a ステージングのアプリ名; heroku logs -t -a 本番のアプリ名
```

### ソースコードへのリンク
Herokuにデプロイすると、アプリケーションをビルドする環境でソースコードのcommit hashを`SOURCE_VERSION`環境変数から参照できます。これを利用して、assetのプリコンパイルの一環としてソースコードのURLを生成します。`rake assets:precompile`すると`config/initializers/version.rb`が生成されます。

`lib/tasks/version.rake`:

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
                'https://github.com/zunda/mastodon'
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

## Add-on
いろいろ入ってる。

```
$ heroku addons

Add-on                                            Plan         Price     State
────────────────────────────────────────────────  ───────────  ────────  ───────
deployhooks (deployhooks-infinite-93817)          http         free      created
 └─ as DEPLOYHOOKS

heroku-postgresql (postgresql-aerodynamic-17416)  hobby-basic  $9/month  created
 ├─ as DATABASE
 ├─ as PG_HOBBY_BASIC
 └─ as DATABASE on ストリーミング用 app

heroku-redis (redis-round-39057)                  hobby-dev    free      created
 ├─ as REDIS
 └─ as REDIS on ストリーミング用 app

librato (librato-colorful-53637)                  development  free      created
 └─ as LIBRATO

logentries (logentries-shallow-65441)             le_tryit     free      created
 └─ as LOGENTRIES

mailgun (mailgun-graceful-35097)                  starter      free      created
 └─ as MAILGUN

rollbar (rollbar-asymmetrical-52355)              free         free      created
 └─ as ROLLBAR

scout (scout-spherical-94295)                     chair        free      created
 └─ as SCOUT

The table above shows add-ons and the attachments to the current app (zundan-mastodon) or other apps.
```

### [Heroku Postgres](https://elements.heroku.com/addons/heroku-postgresql)と[Heroku Redis](https://elements.heroku.com/addons/heroku-redis)
Mastodonに必要なデータサービス。

プロダクション用のHeroku Postgresは$50/月から。値段に見合う性能と信頼性はあると思うけど趣味にはちょっと高い。格納できる行数の十分なHobby Basicプラン($9/月)をつかってます。キャッシュメモリが無いので遅いよ。

Heroku Redisも趣味用のはインスタンスが落ちた場合に記憶が消えます。このインスタンスでは夏に一度消えましたが、一時的にタイムラインが消える以外の大きな問題はなかった、はず。アプリのダッシュボードから遡れる記録も記憶が消えたあとものものになります。

### [Deploy Hooks](https://elements.heroku.com/addons/deployhooks)
Rollbarにリリースがあったことを教えてあげます。

### [Librato](https://elements.heroku.com/addons/librato)
メトリクスを可視化してくれます。無料版なので最近60分のみだけど、デプロイ後にながめるのが楽しい。

![](https://zundan-mastodon.s3.amazonaws.com/media_attachments/files/000/046/693/original/15fe41a6a77706b6.png)

最近24時間のメトリクスはHerokuのダッシュボードから見られます。

![](https://zundan-mastodon.s3.amazonaws.com/media_attachments/files/000/046/694/original/f3ffe8abdb29b23b.png)

[Rubyのメモリアロケーションとガベージコレクションを眺める](https://devcenter.heroku.com/articles/language-runtime-metrics-ruby)には、`Gemfile`に下記を追加し、`heroku/metrics` buildpackを加えます。

```
gem 'barnes'
```

```
$ heroku buildpacks -a ステージングのアプリ
=== Buildpack URLs
1. heroku/metrics
  :
```


### [Logentries](https://elements.heroku.com/addons/logentries)
アプリログを取っておいてくれます。個人的には[Papertrail](https://elements.heroku.com/addons/papertrail)の方が使いやすいんだけど、無料版だと1日の行数があふれちゃうのだ。

### [Mailgun](https://elements.heroku.com/addons/mailgun)
メールの送信。当初はメールを送らずにアカウントの登録をする手段が入っていなかったので使ってます。トゥートの通報をした時に、リモートに行くと思ってた通知はローカルに来て、adminとしてメールを受け取りました。

### [Rollbar](https://elements.heroku.com/addons/rollbar)
例外を記録してくれます。リモートへの配送で起きる例外も拾ってくれて、無料版の件数は溢れてしまう。もうしわけない…

コード内からレポートを送信するよう、`Gemfile`に下記を追加します。

```
gem 'rollbar'
```

### [Scout](https://elements.heroku.com/addons/rolllbar)
[New Relic APM](https://elements.heroku.com/addons/newrelic)と同様、アプリケーション内のメトリクスを記録してくれます。Rubyに特化されていて、エンドポイントごとに消費時間や消費メモリの増加量、データベースへのクエリの時間などをわかりやすく教えてくれる。1日ごとのイベント数がときどき溢れてしまいます。もうしわけないもうしわけない。

コード内からレポートを送信するよう、`Gemfile`に下記を追加します。

```
gem 'scout_apm', '>= 2.3.0.pre2', '< 3.0.pre'
```

### StatsdとDatadog
Add-onではないけれど。

バルス祭りでpumaからのレスポンスだけではなくsidekiqの稼働状況も監視したいと気づいたので、[プルリクエスト](https://github.com/tootsuite/mastodon/pull/5225)を出してみたのですが、「[それstatsdでできるで](https://github.com/tootsuite/mastodon/pull/5225#issuecomment-334435857)」って。

[DataDog](https://www.datadoghq.com/)に無料枠があるようなので、アカウントを作ってMastodonからメトリクスを送るようにしてみました。

アプリのビルドが起きるステージングのアプリには、DataDogのbuildpackを追加しておきます。他にもいろいろ入ってる。

```
$ heroku buildpacks -a ステージングのアプリ
=== Buildpack URLs
  :
2. https://github.com/DataDog/heroku-buildpack-datadog.git
  :
```

本番のアプリにはconfig varでDatadogとstatsdの設定を伝えます。

```
$ heroku config
  :
DD_API_KEY:               ********************************
  :
STATSD_ADDR:              localhost:8125
  :
```

これでRailsやSidekiqが記録してくれるようになる多くのメトリクスをDatadog上で確認できるようになります。例えば[大手インスタンスが落ちていた時のリトライキューの増加](https://mastodon.zunda.ninja/@zundan/99094742618029372)。

![](https://zundan-mastodon.s3.amazonaws.com/media_attachments/files/000/045/495/original/d557c23fcb9a7b3f.png)

楽しい。

ここで、雪餅さんはPrometheusで収集したメトリクスをGrafanaで可視化しておられます。Mastodon Advent Calendar 2017 6日目の[Mastodon の Sidekiq 統計情報を収集・閲覧する。](https://blog.yukimochi.jp/2017/12/prometheus-mastodon-sidekiq.html)をご覧ください！

## インスタンスの統計情報
(2017-12-13追記)

HobbyプランのHeroku Postgresはキャッシュが無くてテーブル掃いたりするとちょっと遅い。https://mastodon.zunda.ninja/about/more に表示されるユーザー数、トゥート数、連合先の数はそれほど最新じゃなくても問題ない(よね？)ので、`app/presenters/instance_presenter.rb`を編集して、一度数えたら長めにキャッシュするようにしてあります。`Rails.cache`はRedisを使ってくれるみたいで、Dynoを再起動してもキャッシュは消えません。

```patch


--- a/app/presenters/instance_presenter.rb
+++ b/app/presenters/instance_presenter.rb
@@ -17,15 +17,15 @@ class InstancePresenter
   end
 
   def user_count
-    Rails.cache.fetch('user_count') { User.confirmed.count }
+    @user_count ||= Rails.cache.fetch('user_count', expires_in: 37.hours) { User.confirmed.count }
   end
 
   def status_count
-    Rails.cache.fetch('local_status_count') { Account.local.sum(:statuses_count) }
+    @status_count ||= Rails.cache.fetch('local_status_count', expires_in: 11.hours) { Account.local.sum(:statuses_count) }
   end
 
   def domain_count
-    Rails.cache.fetch('distinct_domain_count') { Account.distinct.count(:domain) }
+    @domain_count ||= Rails.cache.fetch('distinct_domain_count', expires_in: 17.hours) { Account.distinct.count(:domain) }
   end
 
   def version_number
```

## ローカルタイムラインのためのトゥートのインデックス
(2017-12-25追記)

ぼっちインスタンスでは、[ローカルタイムラインを生成する下記のようなクエリが遅い](https://mastodon.zunda.ninja/@zundan/98830605465042155)ことがあるようです。

```
SELECT "statuses"."id", "statuses"."updated_at" FROM "statuses" LEFT OUTER JOIN "accounts" ON "accounts"."id" = "statuses"."account_id" WHERE ("statuses"."local" = ? OR "statuses"."uri" IS NULL) AND "statuses"."visibility" = ? AND (statuses.reblog_of_id IS NULL) AND (statuses.reply = FALSE OR statuses.in_reply_to_account_id = statuses.account_id) AND "accounts"."silenced" = ? ORDER BY "statuses"."id" DESC LIMIT ?
```

[`status`テーブルの最近のデータがリモート多め未収載多めだったりしてLTLに出せるトゥートが少ないと遅くなるらし](https://gist.github.com/tateisu/58d8e566f67a2cd3aa999c7c4b5e6ee1)く、部分インデックスの作成で改善できるとのこと。

```
> CREATE INDEX accounts_not_silenced ON accounts using btree (id)
WHERE not silenced;

Time: 5044.809 ms

> CREATE INDEX statuses_public_local ON statuses  using btree (id)
WHERE "statuses"."visibility" = 0 
AND (statuses.reblog_of_id IS NULL)
AND (statuses.reply = FALSE OR statuses.in_reply_to_account_id = statuses.account_id) 
AND ("statuses"."local" = TRUE OR "statuses"."uri" IS NULL);

Time: 69976.339 ms
```

[`EXPLAIN ANALYZE`で3.6秒かかっていたものが0.13秒になりました](https://gist.github.com/zunda/ea6744621f3369dca175cf16bd94d831)。ありがたい!