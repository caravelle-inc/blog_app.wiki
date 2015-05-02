## Model
## View

### follow_list.html.erb
- https://github.com/goisesan/blog_app/blob/master/app/views/friendships/follow_list.html.erb#l1
Followって動詞だからページの内容と合ってないよね。

- https://github.com/goisesan/blog_app/blob/master/app/views/friendships/follow_list.html.erb#l4
aとは

- https://github.com/goisesan/blog_app/blob/master/app/views/friendships/follow_list.html.erb#l9&l13
インデント

### follower_list.html.erb

- https://github.com/goisesan/blog_app/blob/master/app/views/friendships/follower_list.html.erb#l3&l10
これ上と大体同じだから共通化してDRYに書けるよね。

- https://github.com/goisesan/blog_app/blob/master/app/views/friendships/follower_list.html.erb#l1
同上。

- https://github.com/goisesan/blog_app/blob/master/app/views/friendships/follower_list.html.erb#l3
同上。

## Controller

- https://github.com/goisesan/blog_app/blob/master/app/controllers/friendships_controller.rb#l16
これちなみになんでFriendshipsなの？

### follow
- https://github.com/goisesan/blog_app/blob/master/app/controllers/friendships_controller.rb#l7&l10

ここも、
```
{
  from_user_id: 1,
  to_user_id: 2
}
```
みたいなハッシュになるってことかな？ハッシュで保存できる方法もわかるといいね！

### follow_destroy
- https://github.com/goisesan/blog_app/blob/master/app/controllers/friendships_controller.rb#l14
unfollowじゃだめなのかな？

- https://github.com/goisesan/blog_app/blob/master/app/controllers/friendships_controller.rb#l16
deleteのこりすぎ。言われたことやれるようになろう。

### follow_list,follower_list

- https://github.com/goisesan/blog_app/blob/master/app/controllers/friendships_controller.rb#l20&l25
もうちょいシンプルな命名できるといいかも。お気に入り一覧がfavoritesにしているみたいに、followsとかfollowersみたいなのはどうかな？follow_listって、followを形容詞的に使ってるけどそういうふうな用法あるんかな。なんとなくは意味わかるんだけどねー


