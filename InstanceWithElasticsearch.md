```
$ heroku addons:create bonsai -a $APP_NAME
$ heroku run rails chewy:deploy -a $APP_NAME
Default type scope order, limit and offset are ignored and will be nullified
Resetting StatusesIndex
  :
rails aborted!
Elasticsearch::Transport::Transport::Errors::Forbidden: [403] {"code":403,"message":"Updates to this cluster have been disabled. Please contact support@bonsai.io for further details."}
```

2018-02-12 03:56:37 UTC - 2018-02-12 04:17:18 UTC

あー

```
$ heroku config:set ES_ENABLED=true -a $APP_NAME
```