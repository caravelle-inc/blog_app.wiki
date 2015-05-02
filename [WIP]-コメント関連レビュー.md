# Comment

**使っていないルーティングは消すこと。**

## View

### edit.html.erb
- https://github.com/goisesan/blog_app/blob/master/app/views/comments/edit.html.erb
日本語で書く
- https://github.com/goisesan/blog_app/blob/master/app/views/comments/edit.html.erb#l5
ちなみに、これはなんで２つ指定するかとかはわかってる？

## Model
なし

## Controller

- https://github.com/goisesan/blog_app/blob/master/app/controllers/comments_controller.rb#l4
onlyじゃなくてexceptのほうがいいねー

### index
- https://github.com/goisesan/blog_app/blob/master/app/controllers/comments_controller.rb#l8
記事に関係なく、全てのコメントとってきてるってこと？
あと変数は、Comment.allなら@commentはおかしいよね。複数なんだから

- https://github.com/goisesan/blog_app/blob/master/app/controllers/comments_controller.rb#l7
てかこのアクション使って無くない？使ってるならどこか教えて。

### show

- https://github.com/goisesan/blog_app/blob/master/app/controllers/comments_controller.rb#l11
これもつかってないような

### new
- https://github.com/goisesan/blog_app/blob/master/app/controllers/comments_controller.rb#l15&l16
これもつかってないような、、、
いらないやつ残しすぎじゃないかな？

### create
- https://github.com/goisesan/blog_app/blob/master/app/controllers/comments_controller.rb#l22
リダイレクトの時は、noticeするなり、alertするなり(flash)

### set_commentメソッド
- https://github.com/goisesan/blog_app/blob/master/app/controllers/comments_controller.rb#l52
set_commentなのに、articleもとってきている？






