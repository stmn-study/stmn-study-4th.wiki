## ActiveRecordとは
>1 Active Storage とは何か?
Active StorageとはAmazon S3、Google Cloud Storage、Microsoft Azure Storageのような クラウドストレージサービスへのファイルのアップロードとそれらのファイルをActive Recordオブジェクトに添付することを容易にします。 開発およびテスト用のローカルディスクベースのサービスが付属しており、ファイルをバックアップおよび移行用の従属サービスにミラーリングすることができます。Active Storageを使用すると、アプリケーションはImageMagickで画像のアップロードを変換し、 PDFやビデオなどの非画像アップロードの画像表現を生成し、任意のファイルからメタデータを抽出することができます。

https://railsguides.jp/active_storage_overview.html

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


## ファイルをモデルに添付する

### has_one_attached

> has_one_attachedマクロは、レコードとファイルの間に1対1のマッピングを設定します。各レコードには1つのファイルを添付できます。たとえば、アプリケーションにUserモデルがあるとします。各userにavatarを持たせたい場合は、以下のようにUserモデルを定義してください。


```
class User < ApplicationRecord
  has_one_attached :avatar
end
```


```

class SignupController < ApplicationController
  def create
    user = User.create!(user_params)
    session[:user_id] = user.id
    redirect_to root_path
  end
 
  private
    def user_params
      params.require(:user).permit(:email_address, :password, :avatar)
    end
end
```

https://railsguides.jp/active_storage_overview.html#has-one-attached

## ドラッグアンドドロップ
https://github.com/Rovak/InlineAttachment

```
$(function () {
  'use strict';
  var $form = $('form.article');

  var $token = $("meta[name='csrf-token']").attr('content');
  var $textarea = $form.find('textarea');
  $textarea.inlineattachment({
    uploadUrl: '/articles/upload',
    uploadMethod: 'POST',
    allowedTypes: ['image/jpeg', 'image/png', 'image/jpg', 'image/gif'],
    extraParams: {'authenticity_token': $token},
    urlText: '![article-image:{filename}]'
  });
});

```

## Bootstrap
https://github.com/twbs/bootstrap-rubygem
