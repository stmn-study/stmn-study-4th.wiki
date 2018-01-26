## MVCとは (RubyonRailチュートリアルのおさらい)
Ruby on Railsは、Controller、Model、Viewを組み合わせてウェブアプリケーションを構築するためのフレームワークです。

* Model(モデル): 主にデータベースとのやりとりを担当
* View(ビュー): 主にWebブラウザへのHTMLの表示を担当
* Controller(コントローラ): View(ビュー) と Model(モデル)との間の橋渡しを担当
 
![IMG_15122.jpg](https://cdn-ak.f.st-hatena.com/images/fotolife/k/ke-mori/20171002/20171002113638.png)



## Wikiのテーブル設計(例)
今回の例では、Wikiに書く記事のモデル名を Article とします。

Article(記事)のモデル、コントローラー、ビューを作っていき、さらに必要なルーティングを作成していきましょう。

以下は、これらの作業をまとめて行ないアプリケーションの雛形となる部分をより簡単に作成できるようにしたScaffoldと呼ばれる機能です。

```
$ rails generate scaffold article title:string body:text
```

上記のコマンドを簡単に説明すると、以下の5つのことが起こっています。
* １.マイグレーションファイルの作成
* 2.ルーティングの追加
* 3.コントローラの追加
* 4.モデルの追加
* 5.ビューの追加

順番に見ていきましょう。

### １．マイグレーションファイルの作成
以下のファイルが追加されています。
db/migrate/20171014091431_create_articles.rb

Ruby on Rails内のActiveRecordという機能が以下のRubyコードをSQLに自動翻訳してくれます。

titleとbodyは必須にしたいので、カラムにNOT NULL制約を追加しましょう。

```
class CreateArticles < ActiveRecord::Migration[5.2]
  def change
    create_table :articles do |t|
      t.string :title  # MySQLの制約 NOT NULL を追加します
      t.text :body  # MySQLの制約 NOT NULL を追加します

      t.timestamps
    end
  end
end
```

マイグレーションファイルを実行します

```
$ bundle exec rails db:migrate
```

db/schema.rb にスキーマが反映されていることが確認できればOKです。
(schema.rbはスキーマファイルと呼ばれる、現在のデータベースの構造を記録したファイルです。)

### ルーティングの追加
routes.rbに
resources :articlesが追加されています。

```
config/routes.rb

Rails.application.routes.draw do
  resources :articles  <- これ
end
```

http://localhost:3000/rails/info/routes にアクセスするとルーティング情報が確認できます。
この後の開発でも頻繁に確認するので別タブで開いておくと便利です。

![routes_ _ _schema_rb_-_stmn-study-1th-test-1_-____git_stmn-study-1th-test-1_](https://user-images.githubusercontent.com/20185117/31574925-7e2f2d02-b115-11e7-907b-88bfebaeccd5.png)


### コントローラの追加
app/controllers/articles_controller.rb が追加されています。

### モデルの追加
app/models/article.rb が追加されています。

### ビューの追加
app/views/articles/_form.html.erb
app/views/articles/edit.html.erb
app/views/articles/index.html.erb
app/views/articles/new.html.erb
app/views/articles/show.html.erb

が追加されています。 ◯◯.json.jbuilderは今回は不要なので削除してもらって構いません。


## 記事一覧画面にアクセス

http://localhost:3000/articles にアクセスして下さい。

以下のような画面が出れば成功です。
自由に記事を作ってみて下さい。