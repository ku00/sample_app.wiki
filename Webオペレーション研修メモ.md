# mannual install

## VM上に環境構築

### git

- sample_app持ってくるのにgitが必要だからまずそれをインストールする
  - http://www.server-memo.net/memo/github/github-install.html
- `yum list|grep git` でgitがいるのにgitコマンドが使えない?パスが通ってないだけ?でもremoveもできない
  - インストールしてあるものは `yum list installed` で調べられたというオチ
  - okkun: `rpm -qa` でも一覧が表示される
- make installまで終わったのにgitコマンドが使えない!
  - 一回ssh抜けてもう一度入りなおしたら大丈夫だった

code

```
$ yum install git
```

番外編

- [初心者の頃に知っておきたかった rpm と yum の違いと使い分け](http://blog.inouetakuya.info/entry/20111006/1317900802)

### ruby

- すでにyumでrubyが入ってるけど2.0.0なので本家から最新版(2.2.2)を取ってくる
  - 依存関連のものをインストールしてからやる
  - http://centos.bungu-do.jp/archives/000294.html
- インストール先はデフォルトの/usr/local/binでよさそう

code

```
$ yum install -y gcc wget ncurses-devel gdbm-devel readline-devel libyaml-devel openssl-devel libffi-debel
$ cd usr/local/src
$ wget http://cache.ruby-lang.org/pub/ruby/2.2/ruby-2.2.2.tar.gz
$ tar zxvf ruby-2.2.2.tar.gz
$ cd ruby-2.2.2
$ ./configure
$ make
$ make install
```

### mysqlにする

- Gemfileのsqlite3をmysql2に変更
- bundle
- `sudo service mysqld start` でスタートできない?
   - mariadbってのに置き換わったっぽい
   - `sudo yum install mariadb-server mariadb-devel`
   - https://www.digitalocean.com/community/tutorials/how-to-use-mysql-with-your-ruby-on-rails-application-on-centos-7
   - utf8にしておく
   - http://www.unix-power.net/centos7/mariadb.html
- database.ymlを修正する
  - たぶん合ってる?
- rake db:createできない
  - ExecJS::RuntimeUnavailable: Could not find a JavaScript runtime. See https://github.com/rails/execjs for a list of available runtimes.
  - nodejsが必要っぽい?
  - yumで見つからないからwget使って直でいれる

code

```
# mariadb
$ yum install mariadb-server mariadb-devel
$ vi /etc/my.cnf
  character-set-server=utf8 を末尾に追加
$ systemctl enable mariadb
$ systemctl start mariadb
$ mysql_secure_installation

# nodejs
$ yum install epel-release
$ yum install nodejs
```

### sample_appをcloneしてくる

- 適当にディレクトリ切ってgit cloneするだけ
- bundleしようとしたらrootでするな、壊れるぞと言われた
- しょうがなくexitすると作った鍵とか消えてた(当たり前だけど)
- 作り直し(鍵登録してcloneし直し)
- 再bundleする
- rubyをrootでインストールしてたからかgem installでなんか怒られる(permission denied)
  - 仕方なくrubyをインストールしなおす
- gem install bundlerできない...(permission denied)
  - `You don't have write permissions for the /usr/local/lib/ruby/gems/2.2.0 directory.`
  - sudoもつけられない...
  - http://blog.thingslabo.com/archives/000395.html

code

```
$ git clone https://github.com/takuminnnn/sample_app.git
$ gem install bundler
$ bundle install
```

### rails sしてみる

- portの設定をする
- vagrant reload
  - 失敗...
  - vboxをリビルドすることで解消するらしい http://qiita.com/osamu1203/items/10e19c74c912d303ca0b
- port80で起動できない
  - どうやら1024以上を指定するのが推奨されてるみたい
  - sudoつければ実行は可能
- アクセスできない?
  - プライベートipアドレスの指定を忘れてた
  - vagrantfileにて設定する
- それでもできない?
  - firewallが有効になってる?
  - serviceコマンドはなくなった(systemctlを使う)
  - http://www.tkd55.net/blog/?p=1077
- Address already in use - bind(2) for "0.0.0.0" port 80
  - lsofで調べる(yumで突っ込む)
  - `sudo lsof -i:80`
  - `sudo kill xxxx`
- できた

code

```
$ systemctl disable firewalld

$ rake db:create migrate
$ rails s -b 0.0.0.0 -p 80
```

### rake test

- created_atとか時刻関連がもれなく死ぬ
  - https://stackoverflow.com/questions/4350127/rails-dates-time-and-fixtures
- ActionView::Template::Error: Permission denied @ dir_s_mkdir
  - `sudo gem update` で解決?ではない
  - 普通にパーミッション書き換えればよろしい `chmod -R 777 ~`

code

```
$ rake test
```

## Nginx + Unicorn

### Nginxのインストール

- CentOS7用のがあるのでそちらをrpmを使う
  - `rpm -ivh http://nginx.org/packages/centos/7/SRPMS/nginx-1.8.0-1.el7.ngx.src.rpm`
  - ん?
  ```
  warning: user builder does not exist - using root
  warning: group builder does not exist - using root
  ```
  - buildするためのuserがいないらしい。でもそのユーザを手動でつくるのはおかしいからなんらかのフレームワークが足りてない?(by かすみん)
- とりあえず取ってきたものをbuildする
  - `rpmbuild -ba /root/rpmbuild/SPECS/nginx.spec`
  - http://wingse.blog57.fc2.com/blog-entry-214.html
  - http://spring-mt.tumblr.com/post/26409034144/redis-rpm-centos-6-2
- そして再度
  - `rpm -ivh nginx-1.8.0-1.el7.centos.ngx.x86_64.rpm`
- `sudo systemctl start nginx` で起動
  - ん?? `nginx: [emerg] bind() to 0.0.0.0:80 failed (98: Address already in use)`
  - またお前さんか。lsofからのkillでやるべし
- 成功
```
[root@localhost x86_64]# ps aux|grep nginx
root      9219  0.0  0.1  47520  1140 ?        Ss   12:43   0:00 nginx: master process nginx
nginx     9220  0.0  0.1  47892  1896 ?        S    12:43   0:00 nginx: worker process
root      9222  0.0  0.0 112640   960 pts/0    S+   12:43   0:00 grep --color=auto nginx
```

code

```
$ rpm -ivh http://nginx.org/packages/centos/7/noarch/RPMS/nginx-release-centos-7-0.el7.ngx.noarch.rpm
$ yum install nginx
$ systemctl enable nginx
$ systemctl start nginx
```

### Unicorn

- https://devcenter.heroku.com/articles/rails-unicorn
  - Gemfileにunicornを追記してbundle install
  - config下に設定ファイルを用意
  - Procfileをpumaからunicornに書き換える
- `unicorn_rails -c config/unicorn.rb -E production` で起動してみる
- できない
  - master failed to start, check stderr log for details
  - ログ見ると
  ```
  /usr/local/lib/ruby/gems/2.2.0/gems/fog-1.23.0/lib/fog/rackspace/mock_data.rb:42: warning: duplicated key at line 80 ignored: "name"
/usr/local/lib/ruby/gems/2.2.0/gems/fog-core-1.31.1/lib/fog/core/service.rb:244:in `validate_options': Missing required arguments: aws_access_key_id, aws_secret_access_key (ArgumentError)
  ```
  - そういえば手元だとAWSのアクセスキー等がないんだった
- carrierwave関連の修正
  - fogからfileへ
  - initializers下のcarrierwaveの設定ファイルを無効に
- まだだめ
  - Unknown database 'production' (ActiveRecord::NoDatabaseError)
  - はい
- `bundle exec rake db:create migrate RAILS_ENV=production`
- 成功
```
[vagrant@localhost sample_app]$ ps -ef | grep unicorn
vagrant  15696     1  3 15:32 ?        00:00:01 unicorn_rails master -c config/unicorn.rb -E production -D
vagrant  15701 15696  0 15:32 ?        00:00:00 unicorn_rails worker[0] -c config/unicorn.rb -E production -D
vagrant  15704 15696  0 15:32 ?        00:00:00 unicorn_rails worker[1] -c config/unicorn.rb -E production -D
vagrant  15707 15696  0 15:32 ?        00:00:00 unicorn_rails worker[2] -c config/unicorn.rb -E production -D
vagrant  15714  3447  0 15:33 pts/0    00:00:00 grep --color=auto unicorn
```

code

```
$ unicorn_rails -c config/unicorn.rb -E production
```

### 繋いでみる

- nginxの設定ファイルを用意
  - 元ファイルを残しつつ設定ファイルを作成する
  ```
  sudo cp /etc/nginx/conf.d/default.conf /etc/nginx/conf.d/local.conf
  sudo mv /etc/nginx/conf.d/default.conf /etc/nginx/conf.d/default.conf.bk
  ```
  - http://qiita.com/Salinger/items/5350b23f8b4e0dcdbe23
  - `sudo systemctl restart nginx`
- production用のシークレットキーを用意
  - rake secretしてsecrets.ymlに貼り付け
- assetsファイル作成
  - `bundle exec rake assets:precompile`
- アクセスしてみる
  - 502 Bad Gateway...
- ログを見てみる
  - `vi /var/log/nginx/sample_app_error.log`
  - "/home/vagrant/my_projects/sample_app/" failed (13: Permission denied)
- /etc/nginx/nginx.confのuserを変えてみる
  - nginxからvagrantに
  - http://qiita.com/okitsutakatomo/items/d98e3f4e9120c622ac44
- まだだめ
  - unix:/home/vagrant/my_projects/sample_app/tmp/unicorn.sock failed (2: No such file or directory)
  - socketファイルがいない...
  - config/unicorn.rbで設定したパスと違う `tmp/sockets/unicorn.sock` でした
- ううう
  - 111: Connection refused  
  ```
  connect() to unix:/home/vagrant/my_projects/sample_app/tmp/sockets/unicorn.sock failed (111: Connection refused) while connecting to upstream, client: 192.168.33.1, server: localhost, request: "GET / HTTP/1.1", upstream: "http://unix:/home/vagrant/my_projects/sample_app/tmp/sockets/unicorn.sock:/500.html", host: "192.168.33.10"
  ```
  - ブラウザ上では、「安全な接続ができませんでした」  
  ```
  192.168.33.10:80 への接続中にエラーが発生しました。 SSL received a record that exceeded the maximum permissible length. (エラーコード: ssl_error_rx_record_too_long)
  ```
  - SSL証明書問題かな?
- 証明書の生成
  - https://devcenter.heroku.com/articles/ssl-certificate-self
  - 生成した証明書を/etc/nginx/sslに移動させる
  - nginxの設定ファイルを変更
  - http://ria10.hatenablog.com/entry/20130612/1371037762
- success...!!! https://192.168.33.10/

### 果たしてちゃんと動くのか

メール編

- 登録しようとしたらメール送れない
  - メールサーバにロリポを使ってたのを思い出した
  - とりあえず .bash_profileに環境変数を追記しておく
- できない...
  - unicorn_railsをsudoつけて実行しているため、rootへ環境変数が引き継がれなかったから
  - 引き継ぐためには `-E` で解決できる(by すずぴー)
- `sudo -E unicorn_rails -c config/unicorn.rb -E production`
- メール送信成功

画像編

- ImageMagickを入れる `sudo yum -y install ImageMagick ImageMagick-devel`
- 特に問題なし(投稿だけでなくリサイズもちゃんとされてる)
