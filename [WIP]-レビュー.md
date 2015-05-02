# user

## View

### users/index.html.erb
https://github.com/goisesan/blog_app/blob/master/app/views/users/index.html.erb#L4-L5
aとは？(L4)

### users/show.html.erb
- https://github.com/goisesan/blog_app/blob/master/app/views/users/show.html.erb#L4
コメントアウト消す

- https://github.com/goisesan/blog_app/blob/master/app/views/users/show.html.erb#L6
これもコメントアウト消す

- https://github.com/goisesan/blog_app/blob/master/app/views/users/show.html.erb#L11
昨日のLINEの内容のところ

- https://github.com/goisesan/blog_app/blob/master/app/views/users/show.html.erb#L22
- https://github.com/goisesan/blog_app/blob/master/app/views/users/show.html.erb#L25-L38

HTMLの話だけど、pタグの中にh4は入らない。h4が乱立されてる。HTMLタグの使い方調べておいて。
Railsの問題では無いので、優先順位低めでOK

### users/my_articles.html.erb
https://github.com/goisesan/blog_app/blob/master/app/views/users/my_articles.html.erb
使ってないなら消す

## Model
- https://github.com/goisesan/blog_app/blob/master/app/models/user.rb#l3-4
確認なんだけど、このへん意味分かって使ってる？

- https://github.com/goisesan/blog_app/blob/master/app/models/user.rb#l6-9
この辺の命名がわかりにくい気がする

- https://github.com/goisesan/blog_app/blob/master/app/models/user.rb#l15-17
これ使ってる？

- https://github.com/goisesan/blog_app/blob/master/app/models/user.rb#l19-20
これ具体的に何してるか教えてほしい！研修だと俺は使わなかったから知りたい！

## Controller

- https://github.com/goisesan/blog_app/blob/master/app/controllers/users_controller.rb#l7
命名よくわからない

- https://github.com/goisesan/blog_app/blob/master/app/controllers/users_controller.rb#l7&l11
DRYに

- https://github.com/goisesan/blog_app/blob/master/app/controllers/users_controller.rb#l12
これも命名。11行目との差を明確にしてほしい

# article

## View

### index.html.erb

- https://github.com/goisesan/blog_app/blob/master/app/views/articles/index.html.erb
locals渡してるのに使えてない(_article.html.erbのレビュー参照)

### show.html.erb

- https://github.com/goisesan/blog_app/blob/master/app/views/articles/show.html.erb#l1
HTMLの話だけどulの中にdivは入れられない。HTMLはみんなそこまで分かってないから緩めに見てるけど、それでもちょっと適当に書きすぎ。調べてみてちょ(優先度低)
HTMLは適当に書いて動くけど、ちょっと調べるなりはしてほしい。

- https://github.com/goisesan/blog_app/blob/master/app/views/articles/show.html.erb#l5
Viewに書かない

- https://github.com/goisesan/blog_app/blob/master/app/views/articles/show.html.erb#l8
なんでdivで囲った？いるの？divもh2もブロック要素だよね。HTMLの話なので、今は読み飛ばしてもOK

- https://github.com/goisesan/blog_app/blob/master/app/views/articles/show.html.erb#l13
こんなのbootstrapにあった？bootstrapであるクラスを使って基本的にレイアウトしてっていわなかったっけ？
bootstrap使いこなせてないので、これからもっと勉強しましょう。フロントの話なので、ざっくりで読み飛ばしてOK

- https://github.com/goisesan/blog_app/blob/master/app/views/articles/show.html.erb#l15
indexに同じことかいた

- https://github.com/goisesan/blog_app/blob/master/app/views/articles/show.html.erb#l42
ul使ってるなら子要素はliで書かないと

- https://github.com/goisesan/blog_app/blob/master/app/views/articles/show.html.erb#l43
これもViewに書かない

- https://github.com/goisesan/blog_app/blob/master/app/views/articles/show.html.erb#l47
これもhelperじゃなくてmodel。しかもapplication_helperに書いてるのはおかしくない？

- https://github.com/goisesan/blog_app/blob/master/app/views/articles/show.html.erb#l48
文言(優先度低い)

### new.html.erb
- https://github.com/goisesan/blog_app/blob/master/app/views/articles/new.html.erb#l1
日本語、英語混じってたら違和感あるとは感じなかった？
こういうところ一つとってもすごく大事になるから。しかもArticle Newってよくわからない。

- https://github.com/goisesan/blog_app/blob/master/app/views/articles/new.html.erb#l10&l11
@article.errors.messagsがいっぱいでてきてる。


### edit.html.erb
- https://github.com/goisesan/blog_app/blob/master/app/views/articles/edit.html.erb
newとeditほぼおなじなんだからpartialにしてDRYにできないか考えて

- https://github.com/goisesan/blog_app/blob/master/app/views/articles/edit.html.erb#l12
このへんもDRYにかけそうだよね〜

### favorites.html.erb
- https://github.com/goisesan/blog_app/blob/master/app/views/articles/favorites.html.erb#l1
お気に入りじゃなくて、お気に入り一覧だよね

- https://github.com/goisesan/blog_app/blob/master/app/views/articles/favorites.html.erb#l8
ここもおなじだけど、Viewで書くものじゃないね

- https://github.com/goisesan/blog_app/blob/master/app/views/articles/favorites.html.erb#l10
ここも

- https://github.com/goisesan/blog_app/blob/master/app/views/articles/favorites.html.erb#l17
個別にページ見てても、これがどこのページにも出てる気がする。DRYに書けないか意識しよう

### my_articles.html.erb
- https://github.com/goisesan/blog_app/blob/master/app/views/articles/my_articles.html.erb
全体的にほとんど同じViewな気がします。かなり重複しているのでDRYに書けないか考えよう

- https://github.com/goisesan/blog_app/blob/master/app/views/articles/my_articles.html.erb#l1
これも日本語に

### my_favorites.html.erb

- https://github.com/goisesan/blog_app/blob/master/app/views/articles/my_favorites.html.erb
favorites.html.erbとほぼおなじだよねー

- https://github.com/goisesan/blog_app/blob/master/app/views/articles/my_favorites.html.erb#l29
日本語

### _article.html.erb
- https://github.com/goisesan/blog_app/blob/master/app/views/articles/_article.html.erb#l1
locals使えてない

- https://github.com/goisesan/blog_app/blob/master/app/views/articles/_article.html.erb#l17
下の方にhelperについて書いたから見てみて

- https://github.com/goisesan/blog_app/blob/master/app/views/articles/_article.html.erb#l18-20
ちょっとした文言もちゃんと考える癖つけたほうがいいよ。統一性ないし。

- https://github.com/goisesan/blog_app/blob/master/app/views/articles/_article.html.erb#l18

コードは見やすく
```ruby

# before

<%= button_to "お気に入り", favorite_article_path(article.id), method: :favorite, data: {confirm: "お気に入りに追加しますか"}, class: 'btn btn-primary btn-xs' %>

# after

<%= button_to "お気に入り", favorite_article_path(article.id), method: :favorite, data: { confirm: "お気に入りに追加しますか" }, class: 'btn btn-primary btn-xs' %>
```

- https://github.com/goisesan/blog_app/blob/master/app/views/articles/_article.html.erb#l24
マークアップ(HTML)的な話だけどパッと見なにしてるか分からないな。改行したほうがいいんじゃない？多分横並びにしたかったんだろうけどｗ

## Model
- https://github.com/goisesan/blog_app/blob/master/app/models/article.rb
インデント
- https://github.com/goisesan/blog_app/blob/master/app/models/article.rb#l12
5文字以上じゃ？

- https://github.com/goisesan/blog_app/blob/master/app/models/article.rb#l14
validatesしてるなら、youtube URL空になることないよね。下記参照。俺が勘違いしてるかもだから認識違ったら言って！

https://github.com/goisesan/blog_app/blob/master/app/controllers/articles_controller.rb#l33

- https://github.com/goisesan/blog_app/blob/master/app/models/article.rb#l17
英語のままだからコメントアウトいらない気がする


## Controller

### index

### show
- https://github.com/goisesan/blog_app/blob/master/app/controllers/articles_controller.rb#l10
@commentsって全てのコメント一覧が見れるような名前な気がする。

これは
```ruby
Comment.where(article_id: @article.id)
```
でもいける。

### create

- https://github.com/goisesan/blog_app/blob/master/app/controllers/articles_controller.rb#l21-24
youtube.comが三回も出てるから、定数にしたほうがいいとおもう

- https://github.com/goisesan/blog_app/blob/master/app/controllers/articles_controller.rb#l26-l30
- https://github.com/goisesan/blog_app/blob/master/app/controllers/articles_controller.rb#l35-39
ココ全く同じならDRYに書けるよね。

- https://github.com/goisesan/blog_app/blob/master/app/controllers/articles_controller.rb#l33
これいるの？

### update

- https://github.com/goisesan/blog_app/blob/master/app/controllers/articles_controller.rb#l50
ココ以外もだけど、redirect toしたらflashいれたほうがいいね。どういう状態になったかわからないとユーザーは不安になるよね。

### destroy
- https://github.com/goisesan/blog_app/blob/master/app/controllers/articles_controller.rb#l58-62
コメントアウト消す

### favorite
- https://github.com/goisesan/blog_app/blob/master/app/controllers/articles_controller.rb#l67
インスタンス変数の必要ある？
これやりたいことって、

```
{
  user_id: 1,
  article_id: 2
}
```
みたいなことだよね。
あと命名分かりにくい。セーブしてるのはuser_idとarticle_idだけだよね。
他のインスタンス変数も見てると、アクション名とインスタンス変数一緒にしてるの多くない？たまたまかな？

### favorites
- https://github.com/goisesan/blog_app/blob/master/app/controllers/articles_controller.rb#l75
これは何順で並んでるのかな？orderしなくていいか客員。 80行目も同様
てか、favoritesなのに、current_user.idで指定してるけど命名変じゃない？

### my_favorites

- https://github.com/goisesan/blog_app/blob/master/app/controllers/articles_controller.rb#l79
params[:format]？

- https://github.com/goisesan/blog_app/blob/master/app/controllers/articles_controller.rb#l80
こっちが、favoritesアクションじゃない？my_favoritesって自分(=current_user)のお気に入りした記事が見たいってことだよね。

### favorite_destroy

- https://github.com/goisesan/blog_app/blob/master/app/controllers/articles_controller.rb#l83
英語でいう、V Oの順番がいいな。なんとなくわかるけど

- https://github.com/goisesan/blog_app/blob/master/app/controllers/articles_controller.rb#l85
ここかなり言われてなかった？なおそう。grepなりagして漏れないかチェックしよう

### my_articles
- https://github.com/goisesan/blog_app/blob/master/app/controllers/articles_controller.rb#l92
命名。どういうarticleがインスタンス変数にはいってるか考えて命名つけてみて

## helper
- https://github.com/goisesan/blog_app/blob/master/app/helpers/articles_helper.rb
helperは基本的にViewのヘルパーを書くものだから、これはモデルに書くべきだね。
http://ruby-rails.hatenadiary.com/entry/20140803/1407049200
rails helperみたいな感じでぐぐってみてちょ

modelに書けば引数いらなくなるとおもう。