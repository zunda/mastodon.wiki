# 更新されたコードをデプロイする
## Heroku Buttonを使った場合
- [ ] そのうち

## Heroku CLIを使った場合
- [ ] そのうち

# データベースをmigrateする
```
heroku run rake db:migrate -a $APP_NAME
heroku ps:restart -a $APP_NAME
```