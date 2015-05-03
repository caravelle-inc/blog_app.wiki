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

- https://github.com/goisesan/blog_app/blob/master/app/views/users/show.html.erb#L11&l21
11と21はDRYにできる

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