# データベースを更新する
Hobby-devプランのHeroku Postgresは10000行までしか保存できないという制限があります。プラットフォームが行数の超過に気づくと書き込みができなくなります。その前にHobby-basicに移行しましょう。Hobby-basicのHeroku Postgresは、執筆現在、$9/月かかります。

下記の手順は未検証です

```
heroku addons:create heroku-postgresql:hobby-basic -a $APP_NAME
heroku maintenance:on -a $APP_NAME
heroku ps:scale worker=0 -a $APP_NAME
heroku pg:copy DATABASE_URL HEROKU_POSTGRESQL_<上記で作成したデータベースの色> -a $APP_NAME
heroku pg:promote HEROKU_POSTGRESQL_<上記で作成したデータベースの色> -a $APP_NAME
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

# データベースをmigrateする
```
heroku run rake db:migrate -a $APP_NAME
heroku ps:restart -a $APP_NAME
```