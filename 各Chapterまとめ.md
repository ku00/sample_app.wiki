# 各Chapterまとめ

## まとめを書く前に

- 自分のために書く
- このまとめを読んだときにチュートリアルの流れを把握できる __必要はない__
  - 何をやったかは各Chapterの「What we learned in this chapter」を読めばよいと思っているので
- 自分が学んだことや覚えておきたいことなどを書こうと思う

# Chapter1 - ゼロからデプロイまでするぞ!

- newでアプリケーションの作成

```bash
$ rails _4.2.2_ new hello_app
```

# Chapter2 - デモ用アプリをつくるぞ!

- scaffoldで大体の枠組みをアプリケーションを動作させるのに必要なものをつくってくれる

```bash
$ rails generate scaffold User name:string email:string
```

- [MVCの図](https://softcover.s3.amazonaws.com/636/ruby_on_rails_tutorial_3rd_edition/images/figures/mvc_detailed.png)

- [Controllerの継承関係](https://softcover.s3.amazonaws.com/636/ruby_on_rails_tutorial_3rd_edition/images/figures/demo_controller_inheritance.png)

# Chapter3 - ほぼ静的なページをつくるぞ!

> In this chapter, we will begin developing the professional-grade sample application that will serve as our example throughout the rest of this tutorial.

このChapterから専門家級のサンプルアプリケーションを作り始める。
このChapterでは主な静的ページを作成する。

### なぜ静的ページ?

> Despite its apparent simplicity, making static pages is a highly instructive exercise, rich in implications—a perfect start for our nascent application.

単純な静的ページを作ることは、萌芽期のアプリケーションを作る上でとても役に立つ練習だから。

### 機能ごとにブランチを切って作業するとよい

> it’s a good practice to do our work on a separate topic branch rather than the master branch.

```bash
$ git checkout master
$ git checkout -b static-pages
```

### 作り方

> To get started with static pages, we’ll first generate a controller using the same Rails generate script we used in Chapter 2 to generate scaffolding.

```bash
$ rails generate controller StaticPages home help
```

- generateで生成したcontrollerやmodelはdestroyで削除できる
  - 関連ファイルも削除してくれるので手動で消すよりこちらを使うほうがよい

```bash
$ rails destroy  controller StaticPages home help
$ rails destroy model User
```

- layoutに動的にパラメータを渡したい場合は `provide` というヘルパーメソッドを使うといい

# Chapter4

- `''` は式展開やバックスラッシュ記法が使えない( `""` は使える )
- `nil` や `0` は `!` で真偽値を返すようになる
- 詳しくはパRubyとか読んだ方がよさそう

# Chapter5 - レイアウトするぞ!

- サイトナビゲーションの追加
- Bootstrapを導入してCSSを強化
  - `btn-lg` とか `navbar-fixed-top` とかはbootstrapで使える属性
- 重複してる箇所はpartials使って部分テンプレート化する
- asset pipeline
  - erbとかsassとかcoffeeとかいい感じに変換してくれたり圧縮してくれたりする
- scss
  - nestingとvariables使うと見やすく構造化してくれる
- リンクもrailsが提供してるhoge_path使うと柔軟に対応できるよ

# Chapter6 - Userモデル作るぞ!

- `rails g model Hoge name: string` みたいな形でモデルを生成
- `rails c -s` で生成したモデルを試すことができる
  - `c`はconsole、`s` はsandboxの略
  - sオプションをつけているとdatabaseに変更が加えられても終了時にロールバックしてなかったことにできる
- モデルのattrに様々な制約を課すことができる(validation)
  - `presence`, `lentgh`, `format`, `uniqueness` and more...
- 正規表現にはRubularが便利だよ(よく使ってたなあ)
- Gem `bcrypt` を使ってパスワードをハッシュ化
  - このgemが提供する `authenticate` メソッドでtrueだけを返したい(userレコードはいらない)場合は先頭に `!!` をつける

# Chapter7 - サインアップするぞ!

- `resources :hoge` でfully RESTfulなリソースたちを用意してくれるぞ
- actionの処理の途中で変数の中身なんかを確認したいときは `debugger` つかうとよい
  - 自分は `pry` 使ってるけど
- Gravatarのアイコンは、登録したemailをMD5でハッシュ化したものをurlで渡すと取ってこれる

```ruby
https://secure.gravatar.com/avatar/#{Digest::MD5::hexdigest(email.downcase)}
```

- 不正なパラメータを受け付けないようrailsにはStrong parametersという機能が備わっている
  - 許可するattrを `permit` メソッドで指定する
- サインアップ成功時などにその旨を示す一時的なメッセージにはflashが有効(例: 「サインアップしました!」)
  - flashには `success`, `info`, `warning`, `danger` があり、用途に応じた使い分けが可能

# Chapter8 - ログイン/ログアウトするぞ!

- ログインログアウトはsessionのcreate, destroyで実現できる
- remember_me等の機能で用いるtokenはそのままDBに保存するのはよくないので、ハッシュ(ダイジェスト)化してから保存する

# Chapter9 - ユーザの更新、閲覧、削除をするぞ!

- Friendly forwarding
  1. ログインが必要なページにアクセス
  2. ログイン画面に遷移する(この時sessionにrequest.urlを保存する)
  3. ログインする
  4. i.でアクセスしようしたページにリダイレクトされる(sessionからurlを取り出す)

# Chapter10 - アカウントの有効化とパスワードリセットをするぞ!

- `test/mailers/previews/` 以下を設定することでローカル環境でメールの確認をすることができる
- `send` メソッドでレシーバが持ってるメソッドを呼び出すことができ、引数にシンボルだけでなく文字列でもメソッドを渡すことができる
  - 引数を文字列で渡して変数展開させて、名前の似たメソッドを呼び出すテクニックがある
  - 今回みたいに複数のtokenで同じような処理を行う場合なんかは有効

```ruby
user.send("#{attribute}_digest")
```

# Chapter11 - Micropostsモデルを作るぞ!

- DBのテーブル作成の時に、 `references` を使うとインデックスと外部キーを自動で追加してくれる


```ruby
create_table :microposts do |t|
  t.text :content
  t.references :user, index: true, foreign_key: true

  t.timestamps null: false
end
```

- micropostsもまず初めにモデル単体のテストを走らせてからassociationsを行う
- `user.microposts.build(arg)` でuserに紐付いたmicropostsオブジェクトを生成
- DBからレコードを引っ張ってくる時の順序を `default_scope` で設定することが可能
- renderはcontrollerから呼ぶ場合は2回以上呼べない。viewは特に関係なし
- `request.referrer` でHTTPヘッダのrefererを参照できる

# Chapter12 - ユーザをフォローするぞ!

- has_manyは、クラス名や外部キーを指定することで、本来紐づけるモデル名と異なる名前をつけることができる

```ruby
has_many :active_relationships, class_name: "Relationship",
                                foreign_key: "follower_id"
has_many :passive_relationships, class_name: "Relationship",
                                foreign_key: "followed_id"
```

- belongs_toも同様に変更可能

```ruby
belongs_to :follower, class_name: "User"
belongs_to :followed, class_name: "User"
```

- throughで中間テーブルを指定することで、多対多の自己結合(自分自身のテーブルと結合)を実現できる
  - sourceはthroughからどのattrを参照するのか決定する

```ruby
has_many :following, through: :active_relationships, source: :followed
```

- ルーティングのresourcesにて、`member` メソッドを使うことでネストしたid付きのリソースを生成できる
  - いらない場合は `collection`

```ruby
resources :users do
  member do
    get :following, :followers
  end

  collection do
    get :tigers
  end
end
```
