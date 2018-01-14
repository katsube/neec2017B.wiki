## 目次


## 開発開始前に行う作業
### リポジトリの作成
Gitがインストールされているか確認します。以下のコマンドを打ち、バージョン番号が表示されれば問題ありません。
```bash
$ git --version
git version 1.8.3.1
```

新しくディレクトリを作成し、そのディレクトリをリポジトリにします。`--bare`は最小限のファイルを保存する、`--shared`は複数人でこのリポジトリを更新する可能性がある場合に付加します。ディレクトリではありますが「リポジトリ」だとわかりやすくするために拡張子`.git`を付けておきましょう。
```bash
$ mkdir novel.git
$ cd novel.git
$ git init --bare --shared
Initialized empty shared Git repository in /home/neec/Desktop/novel.git/
```

本当にGitのリポジトリになったか念のため確認します。`ls -la`コマンドを打つなどしファイル一覧を表示してみましょう。以下のようなファイル群が作成されていれば成功です。
```bash
$ ls -la
合計 16
drwxrwsr-x  7 neec neec  111  1月 14 16:47 .
drwxr-xr-x. 3 neec neec   78  1月 14 16:46 ..
-rw-rw-r--  1 neec neec   23  1月 14 16:47 HEAD
drwxrwsr-x  2 neec neec    6  1月 14 16:47 branches
-rw-rw-r--  1 neec neec  126  1月 14 16:47 config
-rw-rw-r--  1 neec neec   73  1月 14 16:47 description
drwxrwsr-x  2 neec neec 4096  1月 14 16:47 hooks
drwxrwsr-x  2 neec neec   20  1月 14 16:47 info
drwxrwsr-x  4 neec neec   28  1月 14 16:47 objects
drwxrwsr-x  4 neec neec   29  1月 14 16:47 refs
```

### Cloneする
開発時にはリポジトリを直接更新していけません。
通常はリポジトリの内容をまるっとコピーし、そのコピーを更新します。ある程度区切りの良いところで更新内容をリポジトリに反映するということを繰り返します。このリポジトリの内容をコピーすることをGitでは『クローン』と呼びます。

```bash

```