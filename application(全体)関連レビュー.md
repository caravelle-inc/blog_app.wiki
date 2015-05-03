## Model
## View

### layouts/application.html.erb

- https://github.com/goisesan/blog_app/blob/master/app/views/layouts/application.html.erb#l9
bodyの外にdivタグいれられないです。background変えたいだけならbodyにつければいいのでは。

- https://github.com/goisesan/blog_app/blob/master/app/views/layouts/application.html.erb#l9
こういうの絶対ダメ。backgroundっていうクラス名は何したいの？backgroundだけ変えたいの？そのdivでやってる機能的な意味を考えて命名はして欲しい。backgroundしか変えない保証はあるの？


- https://github.com/goisesan/blog_app/blob/master/app/views/layouts/application.html.erb#l19&l22
インデント

- https://github.com/goisesan/blog_app/blob/master/app/views/layouts/application.html.erb#l24
- https://github.com/goisesan/blog_app/blob/master/app/views/layouts/application.html.erb#l37
コメントアウト

- https://github.com/goisesan/blog_app/blob/master/app/views/layouts/application.html.erb#l32&l34

日本語ではっきりと分かるようにして。

- https://github.com/goisesan/blog_app/blob/master/app/views/layouts/application.html.erb#l44
ulの中にli要素は入らない。どういう意図でsmallいれたんだろ htmlのことなので優先度低

- https://github.com/goisesan/blog_app/blob/master/app/views/layouts/application.html.erb#l49
- https://github.com/goisesan/blog_app/blob/master/app/views/layouts/application.html.erb#l58
userログインかつadminログインってあるの？普通にelseでいいような。

- https://github.com/goisesan/blog_app/blob/master/app/views/layouts/application.html.erb#l88
controllerの内容とかぶるけどarticle_newの命名

### layouts/_sidebar
- https://github.com/goisesan/blog_app/blob/master/app/views/layouts/_sidebar.html.erb
Newってなんですかねえ。。10件とってきてるなら最新10件とかにすればいいのでは。

- https://github.com/goisesan/blog_app/blob/master/app/views/layouts/_sidebar.html.erb#l4
これもulの中にdivはいらない htmlのことなので優先低 (ちょっとはドキュメント見ながら書こう)

- https://github.com/goisesan/blog_app/blob/master/app/views/layouts/_sidebar.html.erb#l5&l9
日付も出てると分かりやすい気がしなくもないー どうかな、、

### application.css
- https://github.com/goisesan/blog_app/blob/master/app/assets/stylesheets/application.css
ココに書くのはよくない。application.cssには基本的に何も書かないのが良い。別にlayoutファイル作ってそれを読み込むのがいいね。これはおいおい理解していきましょう

- https://github.com/goisesan/blog_app/blob/master/app/assets/stylesheets/application.css
なんかざっと見た感じ多くはbootstrapでできそうなことをわざわざ自前で書いてるように見える。bodyとかはそのままでいいとおもうけど。今回はコメントアウト消しといてくれればOKだわ。

- https://github.com/goisesan/blog_app/blob/master/app/assets/stylesheets/application.css#l38
使ってないなら消す。htmlからも必要ないならタグごと消す

## custom.css.scss
- https://github.com/goisesan/blog_app/blob/master/app/assets/stylesheets/custom.css.scss
コメントアウトだらけなら消して

## Controller
- https://github.com/goisesan/blog_app/blob/master/app/controllers/application_controller.rb#l8
命名気になる、、newを形容詞的につかってるなら後ろからかかるなんてあるかな？なんか、直感的に分からないなー


## ルーティング(config/routes.rb)
- https://github.com/goisesan/blog_app/blob/master/config/routes.rb#l14&l17
使ってないルーティングありそう。もう指摘したけど命名がわかりにくいね
favoritesとmy_favoritesとかルーティング分ける必要ないはず

- https://github.com/goisesan/blog_app/blob/master/config/routes.rb#l51&l53
- https://github.com/goisesan/blog_app/blob/master/config/routes.rb#l69&l136
コメントアウト消せって言われてなかったけ？言われたことをまずできるようになろう

## その他
- https://github.com/goisesan/blog_app/blob/master/config/environments/development.rb#l9&l16
パスワードが全世界に公開されているようです

- https://github.com/goisesan/blog_app/blob/master/.gitignore
.ideaディレクトリはまるまるけした方がいい気がする

- https://github.com/goisesan/blog_app/blob/master/Gemfile#l46&l57
コメントアウト


あとはgitのコミットメッセージがなかなか適当だから(なにしてるかよくわからない)、下の記事とか読んでみると分かりやすいと思う。
http://qiita.com/itosho/items/9565c6ad2ffc24c09364
俺も今呼んだけどこれを取り入れようと思ったー(ちなみに今は俺はワンラインでかいてる)