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
Heroku Buttonを使った場合、あるいは、Heroku CLIを使った場合の手順のどちらかコードを更新した後、データベースをmigrateします。

## Heroku Buttonを使った場合
- [ ] そのうち

## Heroku CLIを使った場合

```
git clone https://github.com/tootsuite/mastodon.git
```

した場合、

```
git pull
git push heroku master
```

など。

## GitHub syncを使っている場合
手元ではPipelinesでステージングのアプケーションに`zunda-ninja-on-heroku`ブランチから自動デプロイするようにしてあります。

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

# データベースをmigrateする
`Procfile`の`release:`の行で`rake db:migrate`するようにすればこの作業は不要です。

```
heroku run rake db:migrate -a $APP_NAME
heroku ps:restart -a $APP_NAME
```