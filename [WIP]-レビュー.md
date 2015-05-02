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