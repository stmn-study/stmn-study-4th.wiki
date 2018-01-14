※ Windowsの方は別途相談してください。

以下をターミナルで実行して下さい。

# homebrewをインストール
[参考URL ](https://brew.sh/index_ja.html)
```
$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

# rubyをインストール

## rbenv、ruby-buildをインストール
```
$ brew install rbenv
$ brew install ruby-build
```
* rbenvとは、rubyのバージョンを管理してくれるツールです。
* ruby-buildは```rbenv install```コマンドを提供するrbenvのプラグインです。

## bash_profileに追記
```
$ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile  # パスを通す
$ echo 'if which rbenv > /dev/null; then eval "$(rbenv init -)"; fi' >> ~/.bash_profile  # rbenvコマンドが存在すればrbenv init -  を実行する
$ source ~/.bash_profile    # 変更が反映される
```

[パスを通すとは？](https://qiita.com/Naggi-Goishi/items/2c49ea50602ea80bf015)

## rubyをインストール
```
$ rbenv install 2.5.0
$ rbenv local 2.5.0
$ ruby -v          # 2.5.0 となっていればOK
```

# bundlerのインストール
```
$ gem install bundler
```
> RubyGemsは、Ruby言語用のパッケージ管理システムであり、Rubyのプログラムと（"gem" と呼ばれる）ライブラリの配布用標準フォーマットを提供している。
> gemを容易に管理でき、gemを配布するサーバの機能も持つ。
> Wikipedia : RubyGems

#### bundlerとは？
プロジェクト内で使うGemのパッケージ管理ツール。
Bundlerを利用することで，アプリケーション単位でgemを管理できます。