

Heroku
======

Deploy
------

2015-06-12 現状ではSQLite3を使ってるのでpostgresqlはいらないかも

```
heroku git:remote -a pkj-ha4go
heroku addons:create heroku-postgresql --name ha4go-db
```

Facebook App ID
---------------

FacebookのAuthでcallbackするアドレスが1AppID/1箇所のようなので

`bundle exec rails s` 用の

```
http://localhost:3000
```

と

```
https://pkj-ha4go.herokuapp.com
```

の2つ分Appを自分のfacebookアカウントで作成しておくと楽。
