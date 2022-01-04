本記事では、
ReactでAPIを扱うため、バックエンドにも少し触れておきます。

LaravelでAPIが作成されたものを用意しました。

あくまでもフロントエンド側の習得がメインなので、こちらにリソースは割きません。

Dockerを使用し、ローカルでAPIサーバーを構築し、PostmanなどのWeb APIのテストクライアントサービスで疎通確認までがゴールです。


## 技術スタック

・ PHP(Laravel)
・ MySQL
・ Docker

## 事前準備

1. [Docker](https://docs.docker.com/get-docker/) をインストール
2. [Postman](https://www.postman.com/downloads/) をインストール
3. [Sequel PRO](https://www.sequelpro.com/) などのDBクライアントツールをインストール

## セットアップ

1. 本レポジトリのCodeをクローンします repo: `git clone https://github.com/rsb28206/learning.git`
2. ルートディレクトに移動
    ```
    cd learning
    ```
3. .envコピー
    ```
    cp .env.example .env
    ```
4. Docker起動
    ```
    docker-compose up -d
    ```
5. APP_KEY発行
    ```
    docker-compose exec app php artisan key:generate
    # .envファイルのAPP_KEY=の後ろに文字列が追加されているのを確認する
    ```
6. ベンダーインストール
    ```
    docker-compose exec app composer install
    # 時間かかるかもしれません。途中で確認が入った場合は、[y]キー押下で進む。
    ```
7. マイグレーション
    ```
    docker-compose exec app php artisan migrate
    ```
8. シーディング
    ```
    docker-compose exec app php artisan db:seed
    ```
9. http://localhost:8080/ にアクセスしてLaravelのウェルカムページが表示されるか確認

## Testing endpoints

1. Postman起動:

    | Description | Method | URL | Params Required | Params Optional |
    |-|-|-|-|-|
    | Return a list of tasks | GET | `http://localhost:8080/api/tasks` | N/A | N/A |
    | Add a task | POST | `http://localhost:8080/api/task?title={title}&date={date}&userIds={userIds}` | `title`, `date` | `userIds` |
    | Edit a task | PUT, PATCH | `http://localhost:8080/api/task/{taskId}?title={title}&date={date}&userIds={userIds}` | `taskId` | `title`, `date`, `userIds` |
    | Delete a task | DELETE | `http://localhost:8080/api/task/{taskId}` | `taskId` | N/A |
    | Mark a task as complete | PUT | `http://localhost:8080/api/task/{taskId}/completed?userId={userId}` | `taskId`, `userId` | N/A |

    NOTE: docディレクトリ配下にTodo%20API.postman_collection.jsonがあります。このファイルをPostmanでインポートするとコレクションとして登録してある上記エンドポイントをすぐに試せます。

## データベース情報
- Database: `mig_db`
- Host: `127.0.0.1`
- Username: `root`
- Password: `secret`
- Port: `33061`

Sequel PRO などのクライアントツールを使ってDBに接続してみましょう
![Sequel PROの例](https://github.com/rsb28206/learning/blob/main/doc/sequel.png)

PostmanでPOSTでTODOを新規作成・更新・削除などして、レコードが追加されたり更新されるのを確認しましょう