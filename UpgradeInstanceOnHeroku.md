# データベースを更新する
Hobby-devプランのHeroku Postgresは10000行までしか保存できないという制限があります。プラットフォームが行数の超過に気づくと書き込みができなくなります。その前にHobby-basicに移行しましょう。Hobby-basicのHeroku Postgresは、執筆現在、$9/月かかります。

```
heroku addons:create heroku-postgresql:hobby-basic --as PG_HOBBY_BASIC -a $APP_NAME
heroku maintenance:on -a $APP_NAME
heroku ps:scale worker=0 -a $APP_NAME
heroku pg:copy DATABASE_URL PG_HOBBY_BASIC -a $APP_NAME
heroku pg:promote PG_HOBBY_BASIC -a $APP_NAME
heroku ps:scale worker=1 -a $APP_NAME
heroku maintenance:off -a $APP_NAME
```

Standard以上のHeroku Postgresでは`pg:copy`よりも[Follower changeover](https://devcenter.heroku.com/articles/upgrading-heroku-postgres-databases#upgrade-with-follower-changeovers)の方がアプリケーションを停止させておく時間が短くて済む可能性が高いです。

# 更新されたコードをデプロイする
Heroku CLIを使った場合、あるいは、Heroku Buttonを使った場合の手順のどちらかコードを更新した後、データベースをmigrateします。

## Heroku CLIを使った場合
[CreateInstanceOnHerokuのデプロイの項](CreateInstanceOnHeroku#%E3%83%87%E3%83%97%E3%83%AD%E3%82%A4)のように、ワーキングコピーの`origin`リモートにMastodonの上流のレポジトリが、`heroku-branch`ブランチにHerokuアプリケーションのコードがある場合は、下記のように更新されたコードをデプロイできます。

まず、ワーキングコピーに上流の変更内容を取得します。

```
cd mastodon
git checkout master
git pull
```

次にHerokuアプリケーションのコードがあるブランチに変更内容を取り込みます。ここでは`v1.6.2`タグの内容を取り込んでみます (執筆時点ではまだこのタグはありません)。

```
git checkout heroku-branch
git merge v1.6.2
```

ローカルに加えた変更内容が更新内容とconflictする場合は、適宜修正が必要です。

修正が終わったらデプロイします。

```
git push heroku heroku-branch:master
```

また、下記の様にPipelinesを使うと作業を省力化できます。

## Heroku Buttonを使った場合
Heroku Buttonでアプリケーションを作成した場合にはそのままではコードを更新することができません。

[CreateInstanceOnHerokuのデプロイの項](CreateInstanceOnHeroku#%E3%83%87%E3%83%97%E3%83%AD%E3%82%A4)を参考に、手元にワーキングコピーを作成してから、上記のHeroku CLIを使った場合と同様に更新してください。

## Pipelinesを使っている場合
手元では[Pipelines](https://devcenter.heroku.com/articles/pipelines)でステージングのアプケーションに`zunda-ninja-on-heroku`ブランチから自動デプロイするようにしてあります。データベースのmigratinのために、下記のRelease Phaseも利用しましょう。

まずは更新をマージしてステージングにデプロイ。

```
$ git checkout master
$ git pull upstream
$ git rebase upstream/master
$ git rev-parse master
ebbbcfef1c805efbf0c6b80e4e9f1d7bcddba2ba
$ git checkout zunda-ninja-on-heroku
$ git merge master
$ git push
$ git checkout master
$ git push
```

あるいはリリース版をマージしてデプロイ。

```
$ git pull upstream
$ git rev-parse v1.3
010e4f2879fe2d31bc01c035d97888d78da7ac03
$ git checkout zunda-ninja-on-heroku
$ git merge v1.3
$ git push
```

masterも進めておこう。

```
$ git checkout master
$ git rebase upstream/master
$ git push
```

次にステージングアプリをちょっと触って問題なさそうならプロダクションにプロモート。

Slugが大きくなりすぎて、`Warning: Your slug size exceeds our soft limit (360 MB) which may affect boot time.`などと警告が出た場合にはビルドキャッシュを消去しておくのがおすすめです。次のデプロイではslugが少し小さくなります。

```
$ heroku plugins:install heroku-repo
$ heroku repo:purge_cache -a $APP_NAME
```

## 脆弱性の発見されたaptパッケージを更新する
v1.4からはslug内に、アプリケーションの動作に必要なaptパッケージを持つようになりました。これらのパッケージに脆弱性が発見されてパッケージが更新された場合には、slug内のパッケージも更新が必要です。上記の手順でアプリケーションをデプロイしてください。

- [ ] slug内のパッケージとバージョンを知る方法

## NameError: uninitialized constant ActiveModel::Type::Text
コードの更新後Puma/Railsのログに下記のようなエラーが見られた場合には、[Railsの更新](https://github.com/tootsuite/mastodon/pull/3121)でキャッシュが非互換になっているのが原因のようです。

```
method=GET path=/api/v1/timelines/public format=*/* controller=Api::V1::Timelines::PublicController action=show status=500 error='NameError: uninitialized constant ActiveModel::Type::Text'

application_controller.rb:76:in `cache_collection'
api/v1/timelines/public_controller.rb:22:in `cached_public_statuses'
api/v1/timelines/public_controller.rb:16:in `load_statuses'
api/v1/timelines/public_controller.rb:9:in `show'
  :
```

しばらく待つか、下記のようなコマンドでキャッシュをクリアすることで解消します。

```
$ heroku run rails c -a $APP_NAME
irb(main):001:0> Rails.cache.clear
=> nil
```

## 401 Access Token is Invalid
ログインしたまま1.4.7へ更新するとHomeやNotificationsの閲覧時に上記のようなエラーダイアログが表示されます。一度ログアウトして再度ログインすることで解消できます。

# データベースをmigrateする
[Release Phase](https://devcenter.heroku.com/articles/release-phase)を利用して`Procfile`の`release:`の行で`rake db:migrate`するようにすればこの作業は不要です。

```
heroku run rake db:migrate -a $APP_NAME
heroku ps:restart -a $APP_NAME
```

v1.4.1からv1.4.2の間に、外部キーが導入されてmigrationが失敗するようになりました:

```
StandardError: An error has occurred, this and all later migrations canceled: 
PG::ForeignKeyViolation: ERROR:  insert or update on table "statuses" violates foreign key constraint "fk_rails_94a6f70399" 
```

この場合は、下記のようにまず外部キーを用意してからmigrateしましょう。Release Phaseを有効にしている場合には、migrationが失敗することでこのrakeタスクがデプロイできていない可能性があるので、一度Release Phaaseを無効にした (例えば`release:`の行をコメントアウトした) コードをデプロイして外部キーを用意する必要があります。

```
heroku run rake mastodon:maintenance:prepare_for_foreign_keys -a $APP_NAME
heroku run rake db:migrate -a $APP_NAME
heroku ps:restart -a $APP_NAME
```
