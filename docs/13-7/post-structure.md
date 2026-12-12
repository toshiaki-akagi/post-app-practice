# 投稿アプリ 構造図の補足表

| まとまり | 実物の場所 | 置くもの |
|:---------|:----------|:--------|
| ルーティング | routes/web.php | どのURLが、どのコントローラーの何を呼ぶか。ログインが要るかどうか |
| コントローラー | app/Http/Controllers/PostController.php | 受け取った内容をどう扱い、どの画面を返すか。どんな値まで受け付けるか |
| 認可 | app/Policies/PostPolicy.php | 誰がその投稿を編集・削除してよいか |
| モデル | app/Models/User.php・Post.php・Category.php | データの読み書きと、テーブルどうしのつながり |
| ビュー | resources/views/posts/index.blade.php・edit.blade.php | 画面に並べるもの |
| データベース | users・categories・postsテーブル | 覚えておく中身 |

認可を独立したまとまりにした理由は、実物が`app/Policies/`という別のフォルダに置かれているからです。