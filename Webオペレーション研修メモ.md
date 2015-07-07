# mannual install

### git

- sample_app持ってくるのにgitが必要だからまずそれをインストールする
[この記事を参考にやる](http://www.server-memo.net/memo/github/github-install.html)
- `yum list|grep git` でgitがいるのにgitコマンドが使えない?パスが通ってないだけ?でもremoveもできない
  - インストールしてあるものは `yum list installed` で調べられたというオチ
- make installまで終わったのにgitコマンドが使えない!
  - 一回ssh抜けてもう一度入りなおしたら大丈夫だった

### homebrew

- [こっち](http://brew.sh/index_ja.html) から入れようとして案の定怒られたので http://brew.sh/linuxbrew/ に従ってインストールする
- Install the Linuxbrew dependencies言われたのでそれも入れる `yum groupinstall 'Development Tools'`
- パスを通して無事完了
- てかなんで入れたんだろ...

## ruby

- すでにyumでrubyが入ってるけど2.0.0なので本家から最新版(2.2.2)を取ってくる
  - 依存関連のものをインストールしてからやる
  - http://centos.bungu-do.jp/archives/000294.html
- インストール先はデフォルトの/usr/local/binでよさそう

## sample_appをcloneしてくる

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

## mysqlにする

- Gemfileのsqlite3をmysql2に変更
- bundle
- `sudo service mysqld start` でスタートできない?
   - mariadbってのに置き換わったっぽい
   - `sudo yum install mariadb-server mariadb-devel`
   - https://www.digitalocean.com/community/tutorials/how-to-use-mysql-with-your-ruby-on-rails-application-on-centos-7
- database.ymlを修正する
  - たぶん合ってる?
- rake db:createできない
  - ExecJS::RuntimeUnavailable: Could not find a JavaScript runtime. See https://github.com/rails/execjs for a list of available runtimes.
  - nodejsが必要っぽい?
  - yumで見つからないからwget使って直でいれる

## rails server

- portの設定をする
- vagrant reload
  - 失敗...
  - vboxをリビルドすることで解消するらしい http://qiita.com/osamu1203/items/10e19c74c912d303ca0b
- port80で起動できない
  - どうやら1024以上を指定するのが推奨されてるみたい
  - sudoつければ実行は可能
- アクセスできない?
  - ipアドレスの指定を忘れてた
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

## rake test

- created_atとか時刻関連がもれなく死ぬ
  - https://stackoverflow.com/questions/4350127/rails-dates-time-and-fixtures
- ActionView::Template::Error: Permission denied @ dir_s_mkdir
  - `sudo gem update` で解決?なんで?
