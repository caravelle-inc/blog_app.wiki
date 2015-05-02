# search

## View

- https://github.com/goisesan/blog_app/blob/master/app/views/searches/index.html.erb#L6
getで

- https://github.com/goisesan/blog_app/blob/master/app/views/searches/index.html.erb#l3
こういうの適当感あるなーー。実装も大事だけどこういうところもしっかりしよう

- https://github.com/goisesan/blog_app/blob/master/app/views/searches/index.html.erb#l19
HTMLの話だけど、<みたいなのは実体参照でやる。&gt; &lt;で検索してみて。優先順位低め

- https://github.com/goisesan/blog_app/blob/master/app/views/searches/index.html.erb#l19
これより下は別のViewにしたほうがよさそう。

- https://github.com/goisesan/blog_app/blob/master/app/views/searches/index.html.erb#l20
なにも検索してない時は、文言出ないのに違和感

- https://github.com/goisesan/blog_app/blob/master/app/views/searches/index.html.erb#l21
recとは

- https://github.com/goisesan/blog_app/blob/master/app/views/searches/index.html.erb#l35&36
ソース汚い。見やすくしよう


## Model

## Controller
### searches_controller

#### index
- https://github.com/goisesan/blog_app/blob/master/app/controllers/searches_controller.rb#l7
空の配列必要？あと@resultって名前が微妙。何の結果かわからない
#### search

- https://github.com/goisesan/blog_app/blob/master/app/controllers/searches_controller.rb#l18&l20
インデント

- https://github.com/goisesan/blog_app/blob/master/app/controllers/searches_controller.rb#l19
ここで@resultに結果が入っているなら、それをmodelでeachしてハッシュの配列返したメソッドを作って、それをコントローラで呼べば、Viewではレンダリングするだけになる。ここは結構言われてると思うから、なんとなく分かっているかもしれないけど、Viewでなんでもやろうとしないで、modelとcontrollerにも仕事をさせるのが大事。
ここは分からなかったらきいてくださいー
命名は上におなじ。

- https://github.com/goisesan/blog_app/blob/master/app/controllers/searches_controller.rb#l18&l22
ん？render rescueってrescue.html.erbをrenderしてるってこと？命名。
