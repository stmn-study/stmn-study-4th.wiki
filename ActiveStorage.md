# 設定

データベースを作っていない場合はまず以下を実行してください。
```
$ bundle exec rails db:create
```

以下のコマンドで、実行可能なrailsコマンド一覧を確認します。
```
$ bundle exec rails -T
```

以下のrailsコマンドが用意されています。
```
rails active_storage:install             # Copy over the migration needed to the application
```

以下を実行します。
```
$ bundle exec rails active_storage:install  # ActiveStorageに必要なマイグレーションファイルを作成します。
$ bundle exec rails db:migrate # active_storage_blobs と active_storage_attachments というテーブルが作成される
```

