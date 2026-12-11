# rails-lab

Rails の学習用プロジェクトです。Docker Compose で Ruby 3.4、Rails 8.1、PostgreSQL 18 を動かします。

## 起動

Docker Desktop を起動し、リポジトリのルートで実行します。

```sh
docker compose run --rm --build web bin/rails db:prepare
docker compose up -d
```

[http://localhost:3100](http://localhost:3100) を開きます。Rails はコンテナ内の 3000 番ポートで待ち受けます。

## 確認と停止

```sh
docker compose ps
docker compose logs -f web
```

Rails から PostgreSQL への接続を確認するには、次のコマンドを実行します。`1` が返れば接続できています。

```sh
docker compose exec web bin/rails runner \
  'puts ActiveRecord::Base.connection.select_value("SELECT 1")'
```

`docker compose down` で停止します。データベースは `postgres_data` ボリュームに保存されます。

## RubyMine

[.devcontainer/devcontainer.json](.devcontainer/devcontainer.json) は Compose の `web` サービスを参照します。RubyMine でこのファイルを開き、左余白のアイコンから **Create Dev Container and Mount Sources…** を選ぶと、手元のプロジェクトをマウントして開けます。
