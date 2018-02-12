```
$ heroku addons:create bonsai -a $APP_NAME
$ heroku run rails chewy:deploy -a $APP_NAME
Default type scope order, limit and offset are ignored and will be nullified
Resetting StatusesIndex

```

2018-02-12 03:56:37 UTC - 

```
$ heroku config:set ES_ENABLED=true -a $APP_NAME
```