# [Linux サーバーへのインストール]

このページでは、LAMP スタック（Linux、Apache、MySQL、PHP など）を使用している Linux ウェブサーバーに Wavelog をインストールするために必要な手順を説明します。Linux には様々なディストリビューションが存在するため、サーバーの設定内容は基本的にご自身で決めていただけます。このガイドは [Debian](https://www.debian.org) / [Ubuntu](https://ubuntu.com) を対象としているため、ここで説明する手順は他のディストリビューションには当てはまらない場合があります。

# 前提条件

* その他の前提条件をサポートできる最新の Linux インストール。
   * 推奨環境:
      * Debian 11 または 12
      * Ubuntu 22.04

* Web サーバー (Apache >= 2.4 または nginx など)
* [MySQL](https://www.mysql.com) または [MariaDB](https://mariadb.org)
   * InnoDB が利用可能で、デフォルトのエンジンとして設定されていること
* [PHP](https://www.php.net) 8.2 以降 (8.3 でも問題なく動作するようです):
   * php-curl
   * php-mbstring
   * php-mysql
   * php-xml
   * php-zip
   * php-gd
* もちろん、Web ブラウザも必要です。
   * ビューポートの最小解像度：1024x768（公式サポートなし！）
   * ブラウザビューポートの推奨最小解像度：HD以上

# インストール
## 1. LAMPスタックの準備

### Debian

適切なオペレーティングシステム、データベースサーバー、Webサーバーのインストールは、このガイドの範囲外ですが、導入に役立つリソースが豊富にあります。DigitalOceanの以下のガイドを参考に、[Debian](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mariadb-php-lamp-stack-on-debian-11/)または[Ubuntu LTS](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-22-04/)をセットアップしてください。

**LAMP スタックをインストールしたら**、必要な PHP モジュールが利用可能であることを確認してください。デフォルトではすべてのモジュールがインストールされるわけではありません。

```bash
sudo apt install php-curl php-mysql php-mbstring php-xml php-zip php-gd
```

Web サーバーとして Apache2 を使用している場合は、これらも必要になる場合があります。

```bash
sudo apt install libapache2-mod-php
```

インストールされているバージョンを確認するには、``php -v``` を使用します。最低バージョンは PHP 7.4 です。

> [!NOTE]
> ### nginx の設定
> Web サーバーとして nginx を使用している場合は、PHP ハンドラーが .php を正しく処理していることを確認する必要があります。アドレスが `.php` で終わる場合だけでなく、.php も正しく処理していることを確認してください。<a href="https://github.com/magicbug/cloudlog/issues/1613" target="_blank">こちらの問題</a>をご覧ください。設定の基本的な変更点は次のとおりです（ドル記号を削除してください）。
>
>```
> # PHP スクリプトを FastCGI サーバーに渡します
> #
>- location ~ \.php$ {
>+ location ~ \.php {
>```
> ⚠️ この値を変更したら、インストールを続行する前に nginx ウェブサーバーを再起動してください。

### Arch Linux / Manjaro Linux
```bash
# LNMP スタックと依存関係をインストールするには、次のコマンドを実行できます。
sudo pacman -S git nginx php-fpm php-gd php mariadb
# このコマンドは mariadb を初期化します。すでにデータベースが実行中の場合は実行しないでください。
mariadb-install-db --user=mysql --basedir=/usr --datadir=/var/lib/mysql
# mariadb を再起動します
systemctl restart mariadb
```

/etc/php/php.ini を編集し、以下の行のコメントを解除します
```
extension=gd
extension=mysqli
```

## 2. Git を使用して Wavelog をダウンロードします

インストールとアップデートを容易にするために、[Git](https://git-scm.com/) を使用して Wavelog アプリケーションファイルを取得することをお勧めします。Linux ディストリビューションには Git が既にインストールされている可能性が高いです。インストールされていない場合は、`sudo apt-get install git` を使用して取得してください。

`git clone` コマンドは、[GitHub](https://github.com/wavelog/Wavelog) のリポジトリから Wavelog の最新ビルドを取得するために使用されます。このコマンドは、アプリケーションファイルを現在の状態で _master_ ブランチにダウンロードします。

```bash
git clone https://github.com/wavelog/Wavelog.git [output_directory]
```
_output_directory_ は、アプリケーションファイルをローカルに作成するディレクトリのフルパスに置き換えます（角括弧は含めないでください）。例えば、DocumentRoot ディレクトリとして _/var/www/html を使用するサイトで Apache を設定した場合、コマンドは次のようになります。
`git clone https://github.com/wavelog/Wavelog.git /var/www/html`
サイト設定の詳細については、[[Webserver Configurations]] を参照してください。

## 3. ディレクトリの所有権とパーミッションの設定

通常動作中、Wavelog はルートディレクトリ（前の手順でファイルを解凍したディレクトリ）内の特定のファイルとディレクトリに書き込みを行う必要があります。これらのディレクトリのパーミッションと所有権を適切に設定する必要があります。

以下のフォルダは PHP による書き込み権限が必要です。

* /application/config/
* /application/logs/
* /backup/
* /updates/
* /uploads/
* /images/eqsl_card_images/

⚠️ **警告 1**: 以下のコマンドは、Ubuntu/Debian のデフォルトの _www-data_ ウェブサーバーグループを使用していることを前提としています。特に他のディストリビューションを使用している場合は、この設定になっていることを確認し、異なる場合は以下のコマンドを適切に変更してください。

⚠️ **警告2**: 前の手順でGitリポジトリを別の場所にクローンした場合は、以下のコマンドの `/var/www/html` を適切なディレクトリに置き換えてください。

**⚠️ 警告3**: 侵入者や攻撃からシステムを保護するのは、お客様の責任です。これらのコマンドと権限は、Wavelogを起動して実行するための例に過ぎず、安全なシステムを実現するためのガイドではありません。インストール後にこれらの権限を確認し、よりきめ細かいアクセス制御が必要と判断した場合は、適切な変更を行ってください。

基本的な権限を設定します（ほとんどの場合で動作します）。ディレクトリの調整を忘れないでください。
```bash
directory=/var/www/html

# debian
sudo chown -R www-data:www-data $directory
# arch linux / manjaro linux
sudo chown -R http:http $directory

# ディレクトリとファイルのパーミッションを変更
sudo find $directory -type d -exec chmod 755 {} \;
sudo find $directory -type f -exec chmod 664 {} \;
```

これらのパーミッションは設定によって異なる場合があります。

## 4. SQL データベースとユーザーを作成する

Wavelog では、アプリケーションとユーザー設定、そしてログブックなどのユーザーデータを保存するために、MySQL データベースが必要です。

空のデータベースを作成する基本的な手順は、MySQL と MariaDB でほぼ同じです。ここでその手順について説明します。ただし、データベースとサーバーのセキュリティ保護に関する具体的な手順は異なります。 Apacheの設定と同様に、これらの手順は本ガイドの範囲外ですが、[MariaDBのドキュメント](https://mariadb.com/kb/en/mysql_secure_installation/)または[MySQLのドキュメント](https://dev.mysql.com/doc/refman/8.0/en/mysql-secure-installation.html)を参考に設定してください。

まずは、`mysql`コマンドを使って_root_ユーザーとして接続してみましょう。サーバーが既に別の設定になっている場合は、データベース作成権限を持つ別のユーザーが設定されている可能性があります。その場合は、そのユーザー名を代用できます。`mysql`クライアントを使った接続の詳細については、[MySQLのドキュメント](https://dev.mysql.com/doc/mysql-getting-started/en/#mysql-getting-started-connecting)をご覧ください。

MySQL: `sudo mysql -u root -p`

MariaDB: `sudo mariadb -u root -p`

Wavelog 用のデータベースを作成するには、以下のコマンドを実行します。`db_name` は任意の名前（例：`wavelog`）に置き換えてください。この名前は、後で Wavelog インストールウィザードで必要になるので、メモしておいてください。

``sql
CREATE DATABASE db_name;
``

次に、ユーザーを作成し、Wavelog データベースに対する権限を付与します。MySQL/MariaDB サーバーに有効な非 root ユーザーが既に存在する場合は、新しいユーザーの作成は任意です。`db_name` は先ほどデータベース用に選択した名前に、`user1` は作成するユーザー名（例：`waveloguser`）、`password1` は [実際の強力なパスワード](https://www.lastpass.com/password-generator) に置き換えてください。ユーザー名とパスワードは、後でWavelogインストーラーを実行する際に必要となるため、大切に保管してください。

```sql
CREATE USER 'user1'@localhost IDENTIFIED BY 'password1';
GRANT ALL PRIVILEGES ON db_name.* TO 'user1'@'localhost';
QUIT
```

## 5. Webサーバーの設定

[Webサーバー設定](Webserver-Configurations)ページに従って、任意のWebサーバーを設定します。

## 6. Wavelogインストーラーの実行

インストーラーを実行する必要があります。この時点で、`<url-to-wavelog>/install` を開き、ガイドに従ってください。

* 作業相手がLoTWを使用しているかどうかを確認するには、`https://<URL-To-Wavelog>/index.php/update/lotw_users` を実行してください。これは初回実行ですが、今後は毎週 cron から実行する予定です。

# インストール後のタスク

## Cronジョブを作成してWavelogタスクを自動化する
Cronジョブを使用して、Wavelogの定期的なメンテナンスタスクの一部を自動化できます。手順については、[[推奨されるCronジョブとCronマネージャー]]をご覧ください。

初回ログイン後、Wavelogでいくつかの設定を行う必要があります。ダッシュボードの警告に従ってください。
