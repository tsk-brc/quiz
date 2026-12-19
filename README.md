# クイズ練習・勉強ツール

自分がクイズの勉強をするのに最低限の機能を有している。<br>
そのため、CSSは適用していない。<br>
見た目は良くないが、それも悪くないだろう。<br>
<br>

## 機能

### 早押しクイズ練習
暗記済、暗記不要のデータからのみ出題される。<br>
押しポイントの練習を行える。
<br>
<br>
### クイズ知識習得
DBに登録してある問題全てから出題される。<br>
出題形式はペーパーテストと同じ。<br>
正解、不正解の数を記録することもできる。<br>
<br>
<br>
### 画像クイズ練習
imagesフォルダ配下のjpgファイルをランダムで表示する。<br>
jpgのファイル名を答えとして表示するので、ファイル名を答えとして設定しておく必要がある。
<br>
<br>
### みんなでクイズ
問題と答えをランダムで表示する。これにより出題者になることができる。

## 起動

Docker（Docker Compose v2）が必要。

```bash
docker compose up -d --build
```

| 画面 | URL |
|---|---|
| アプリ | http://localhost:8880 |
| phpMyAdmin | http://localhost:8888 |

ホストのMySQLクライアントからは、`127.0.0.1:13306`にユーザー`user`・パスワード`pass`で接続できる。止めるときは`docker compose down`を実行する。

初めて起動したときは、`mysql/init`のSQLでテーブルが作られるが、問題は1問も入っていない。phpMyAdminから`quiz`テーブルに登録する。画像クイズの画像は`web/images`に置く。問題と画像はGitに入らない。

## DBのデータ

問題のデータは`mysql/data`にあり、`.gitignore`で除外しているのでGitには入っていない。消えると戻せないので、バックアップを取っておく。

### バックアップ

```bash
docker compose exec -T db sh -c 'mysqldump -uroot -p"$MYSQL_ROOT_PASSWORD" --single-transaction --set-gtid-purged=OFF --databases quiz' > ~/quiz-backup-$(date +%Y%m%d).sql
```

- 書き出し先はリポジトリの外にする。公開リポジトリなので、誤ってコミットしないようにするため
- MySQLはGTIDが有効なので、`--set-gtid-purged=OFF`を外すと、同じサーバーに戻すときに`ERROR 3546`で失敗する

### リストア

```bash
docker compose exec -T db sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD"' < ~/quiz-backup-YYYYMMDD.sql
```

`quiz`テーブルを作り直してから流し込むので、今のデータはバックアップの内容に置き換わる。

## テーブル定義を変える

`mysql/init`に`YYYYMMDD_内容.sql`の名前でSQLを追加する。`mysql/init`のSQLは、`mysql/data`が空の状態で初めて起動したときしか流れないので、今あるDBには次のコマンドで流す。

```bash
docker compose exec -T db sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" quiz' < mysql/init/YYYYMMDD_内容.sql
```

## イメージを更新する

PHP・MySQL・nginx・phpMyAdminのイメージは、`8.6`のようにminorまでのタグで指定している。patchの更新を取り込むときは、次を実行する。

```bash
docker compose pull
docker compose build --pull
docker compose up -d
```

MySQLのメジャーバージョンを上げるときは、古いデータディレクトリを読めないことがある。上げる前にバックアップを取り、`mysql/data`をリポジトリの外へ移してから`git checkout -- mysql/data/.gitkeep`で空のディレクトリを作り直し、起動してからリストアする。

## チェック（CI）

PRとmasterへのpushで、GitHub Actionsの`lint`ジョブが次を確かめる。ローカルでは`bin/ci`で同じチェックを実行できる。Dockerの中で動くので、ホストにPHPやComposerは要らない。

- `docker compose build`が通る
- `web`配下のPHPファイルに構文エラーが無い（`php -l`）
- コーディング規約（PSR-12）に違反していない（PHP_CodeSniffer）。1行120字を超えたなどの警告は表示されるが、失敗にはしない
- 静的解析でエラーが無い（PHPStanのレベル1）
- 開発用のツールに脆弱性が無い（`composer audit`）

チェックは`php/Dockerfile`の`ci`ステージのイメージで動くので、PHPのバージョンはアプリと同じになる。

規約違反の多くは自動で直せる。`bin/ci`を一度実行してイメージを作ってから、次を実行する。`web`配下のファイルがすべて書き換わる。

```bash
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/app" -w /app quiz-ci vendor/bin/phpcbf
```

PHPStanのエラーのうち、CIを入れる前からあったものは`phpstan-baseline.neon`に入れてあり、失敗にならない。そのエラーを直したら、`phpstan-baseline.neon`からその項目を消す。残したままだと、一致するエラーが無いとしてCIが失敗する。

ローカルの`bin/ci`は、Gitに追加していない`web`配下のファイルもチェックする。

masterはルールセットで保護していて、PRを通さないと変更できない。`lint`が失敗しているPRはマージできない。

## 依存の更新（Dependabot）

Dependabotが週1回、次の依存に新しい版が出ていないか確かめ、PRを作る。

- Composerで入れた開発用のツール
- GitHub Actionsのアクション
- Dockerのイメージ（`php/Dockerfile`・`mysql/Dockerfile`のFROMと、`docker-compose.yml`のnginx・phpMyAdmin）

ComposerとActionsのminor・patchの更新は、エコシステムごとに1つのPRにまとまり、`lint`が通ると自動でマージされる。majorの更新は手でマージする。

Dockerのイメージの更新は自動でマージしない。タグをminorまでで指定しているので、来るのはminor以上の更新になる。`docker compose up -d --build`で起動し、全画面を開いて動作を確かめてからマージする。patchの更新は「イメージを更新する」の手順で取り込む。

- MySQLはLTSだけを使うので、9.7より新しいタグ（Innovationリリースの26.xなど）はPRにしない。次のLTSには「イメージを更新する」の手順で手で上げ、`.github/dependabot.yml`の`ignore`の範囲も直す
- nginxはstable（minorが偶数）だけを使うので、mainline（minorが奇数）はPRにしない。`ignore`には1.39までの奇数を書いてあるので、足りなくなったら足す

Dependabot security updatesも有効にしてあり、脆弱性のある依存には、週1回の確認を待たずにPRが来る。
