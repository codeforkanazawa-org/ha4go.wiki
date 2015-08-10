Heroku
======

Deploy
------

```
heroku git:remote -a pkj-ha4go
heroku addons:create heroku-postgresql --name ha4go-db
```

これで `git push heroku master` で deployできる。

適時、 `heroku run rake assets:precompile` で アセットを準備したり
`heroku run rake db:migrate` で migrateすること。

1stデプロイ時には下記コマンドでDBを初期化しておいてください。移行は migrate できるようになるはず。

```
heroku run rake db:reset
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

### localhost(rails s)の場合 ###

`.env` に書きます。このファイルはaddしないこと。

### Heroku の場合 ###

shellから以下を実行。

```
heroku config:add FACEBOOK_APP_ID=14489980XXXXXXXX
heroku config:add FACEBOOK_APP_SECRET=af51324bc859b7XXXXXXXXXXXXXX
```

参考情報
--------

http://www.ownway.info/Ruby/heroku/how/management/database


SMTP Server
============

メールサーバの情報は以下の内容を `.env` に書くか、環境変数で渡してください。
(これらは secrets.yaml で展開されます。)

```
SMTP_SERVER='smtp.gmail.com'
SMTP_PORT=587
SMTP_DOMAIN='sample-domain.com'
SMTP_USER='sender@sample-domain.com'
SMTP_PASSWORD='sender_no_password'
```

