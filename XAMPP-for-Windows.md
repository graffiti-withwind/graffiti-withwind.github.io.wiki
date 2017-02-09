# XAMPP For Windows

* [XAMPP](https://www.apachefriends.org/jp/index.html)
* [Windows Frequently Asked Questions](https://www.apachefriends.org/faq_windows.html)

-----------

## ダウンロード＆インストール
XAMPPトップページの他、[ダウンロードページ](https://sourceforge.net/projects/xampp/files/XAMPP%20Windows/) からダウンロード可能。
特にこだわりが無い限り、インストーラー付きのファイル(*VC11-installer.exe)でインストールする。

-----------

## 初期設定

### MySQLのrootのパスワード変更

XAMPPはMySQLのrootのパスワードの初期値はパスワード無し。
rootのパスワード変更は `shell` を立ち上げて以下のコマンドを発行する。

```shell
mysqladmin.exe -u root password [password phase]
```
※[password phase]にパスワードを入力する。

MySQLのrootパスワードを変更した際には、phpMyAdminの設定ファイル `config.inc.php` の変更も必要。

`$cfg['Servers'][$i]['password'] = '';` → `$cfg['Servers'][$i]['password'] = '[password phase]';`

* [phpMyAdminのconfig.inc.php](https://gist.github.com/graffiti-withwind/a6c1b582803b990a6db2f7442a70b6f2)

-----------

## カスタマイズ

### PHPのバージョン変更

#### 1.必要なバージョンのzip(7z)ファイルをダウンロード

[ダウンロードページ](https://sourceforge.net/projects/xampp/files/XAMPP%20Windows/) から必要なPHPのバージョンがあるファイルをダウンロードする。この時はインストーラー付きファイル(*VC11-installer.exe)ではなく、zip(7z)ファイルにする。

#### 2.必要なPHPファイルをxamppフォルダに入れる。

解凍したxamppフォルダから `phpフォルダ` を取り出す。既にインストールされているxamppフォルダにコピペする。
この時、必要であればフォルダ名を変更しておく。

* 既にインストールされているphpフォルダ: `C:\xampp\php`
* 新たに使うphpフォルダ(参考例:v5.6.19): `C:\xampp\php-5.6.19`

#### 3.Apacheの設定を修正

基本的には以下のようにパスの書き換えのみ。

`C:\xampp\php` → `C:\xampp\php-5.6.19`

* 変更する設定ファイル: `C:\xampp\apache\conf\extra\httpd-xampp.conf`
* [変更の参考例](https://gist.github.com/graffiti-withwind/2c82791fe062902c5d5ad0ef0d98d090)

#### 4.Apacheの再起動

PHPのバージョンを変えるときは以下のような手順をおこなう。

1. Apacheの設定ファイルを変更する。
2. Apacheの再起動。


### MySQLのユーザー登録

#### 1.phpMyAdminにアクセス

ブラウザで `http://localhost/phpmyadmin/` にアクセス。

`User accounts > Add user account` を選ぶ。

#### 2.ユーザー情報の入力

* User name: 「テキスト入力項目の値を利用する」を選択し、ユーザー名を入力。
* Host name: 通常は「ローカル」を選択。
* パスワード: パスフレーズを入力。
* Re-type: 上記のパスワードを再入力。
* Database for user account: CPIに合わせる場合は「ワイルドカード(ユーザ名_%)に該当するデータベースにすべての特権を与える。」にチェックをいれる。
* グローバル特権: 特に問題なければ、「Check All」にチェックをいれる。

全て入力したら、「実行」ボタンを押す。

#### 3.エラーが発生した場合

「`C:\xampp\mysql\lib\plugin`のフォルダが無い」というエラーが発生した場合は、空でいいのでフォルダをつくる。

-----------

## 注意点

### Windows10を使っている場合

IIS(インターネットインフォメーションサービス)がデフォルトで立ち上がっているため、XAMPPのApacheの80ポートを衝突する。
必要で無ければ、IISを無効にする。

`コントロールパネル > プログラムと機能 > Windowsの機能の有効化または無効化 > インターネット インフォメーション サービス` を選択。
チェックを外す。

