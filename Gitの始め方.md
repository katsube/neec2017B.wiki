## 目次
1. [開発開始前に行う作業](#開発開始前に行う作業)
    1. [リポジトリの作成](#リポジトリの作成)
    1. [Cloneする](#cloneする)
1. [一般的な利用方法](#一般的な利用方法)
    1. [stageの状態を確認する](#stageの状態を確認する)
    1. [stageにファイルを追加する](#stageにファイルを追加する)
    1. [commitする](#commitする)
    1. [pushする](#pushする)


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
開発時にはリポジトリを**直接更新するのはNG**です。
通常はリポジトリの内容をまるっとコピーし、そのコピーを更新します。ある程度区切りの良いところで更新内容をリポジトリに反映するということを繰り返します。Gitではリポジトリの内容をコピーすることを『クローン』、コピーした内容のことを『作業ディレクトリ(ワーキングディレクトリ)』と呼びます。

以下の例は新しく`novel`ディレクトリを作成し、作業ディレクトリとしています。
```bash
$ mkdir novel
$ cd novel
$ git clone ../novel.git/ .
Cloning into '.'...
warning: You appear to have cloned an empty repository.
done.
```

ここで`ls -la`をしてみましょう。以下のように`.git`という名前のディレクリが作成されているのがわかります。この中はGitの管理情報が記録されていきます。Linuxではファイル(ディレクトリ)名の先頭に'.'が付く物は隠しファイルとして扱われますので、通常触ることはほとんどありません。Gitの作業ディレクトリか確認するための簡易的な手段として用います。
```bash
$ ls -la
合計 0
drwxrwxr-x  3 neec neec  17  1月 14 16:59 .
drwxr-xr-x. 4 neec neec  94  1月 14 16:59 ..
drwxrwxr-x  7 neec neec 111  1月 14 16:59 .git
```

## 一般的な利用方法
### stageの状態を確認する
### stageにファイルを追加する
### commitする
### pushする
