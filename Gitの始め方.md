## 目次
1. [開発開始前に行う作業](#開発開始前に行う作業)
    1. [ユーザー情報の登録](#ユーザー情報の登録)
    1. [リポジトリの作成](#リポジトリの作成)
    1. [Cloneする](#cloneする)
1. [基本的な利用方法](#基本的な利用方法)
    1. [大まなか流れ](#大まなか流れ)
    1. [stageの状態を確認する](#stageの状態を確認する)
    1. [stageにファイルを追加する](#stageにファイルを追加する)
    1. [commitする](#commitする)
    1. [pushする](#pushする)

## 開発開始前に行う作業

### ユーザー情報の登録
Gitを使い始める前にあなたが何者なのかを定義しておきましょう。この作業は環境ごとに一度だけ行えばOKです。

以下のコマンドを打ちます。シングルコーテーション内は自分の名前やメールアドレスなどに変更してください。GitHubのアカウントを作成している場合、メールアドレスは同じ物を使用すると良いでしょう。

```bash
$ git config --global user.name 'Makito Katsube'
$ git config --global user.email 'katsubemakito@gmail.com'
```

また同時に以下のコマンドも打ちます（詳細はここでは割愛します）

```
$ git config --global push.default current
```

成功しても特に何か表示がされるわけではありませんが、ホームディレクトリに `.gitconfig`というファイルが新たに作成されています。試しに覗いてみましょう。先ほど入力した内容が記録されていたでしょうか？

```bash
$ ls -la ~/.gitconfig
-rw-rw-r-- 1 neec neec 63  1月 14 17:28 /home/neec/.gitconfig

$ cat ~/.gitconfig 
[user]
	name = Makito Katsube
	email = katsubemakito@gmail.com
[push]
	default = current
```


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

## 基本的な利用方法
### 大まなか流れ

<pre>
1) ファイルを作成、更新  
  　↓  
2) 「ステージ」領域にファイルを追加  
  　↓  
3) 「ステージ」領域をcommit（作業内容の確定）
　　↓  
4) キリが良い？  
　　　[Y] リポジトリにpush  
　　　[N] 1)に戻る
</pre>


### stageの状態を確認する
Gitには『ステージ』という概念があります。

commitする前にどのファイルを対象とするか指定をする領域があり、この領域のことをステージと呼びます。commitした内容を変更することはあまり好ましいことではりません。本当にcommitして良い内容かステージで十分に確認を行いましょう。  
　※ステージ自体は作業ディレクリ内(の.git/内)にあります。

まずステージが現在どういう状態か確認するため`git status`コマンドを打ちます。

```bash
$ git status
# On branch master
#
# Initial commit
#
nothing to commit (create/copy files and use "git add" to track)
```

現状はまだファイルが何も存在しないため特別な情報は表示されません。ここで何でも良いのでファイルを作成し再度`git status`を打ってみます。

```bash
$ echo "Hello Git." > foo.txt
$ ls -la
合計 4
drwxrwxr-x  3 neec neec  31  1月 14 17:20 .
drwxr-xr-x. 4 neec neec  94  1月 14 16:59 ..
drwxrwxr-x  7 neec neec 111  1月 14 17:18 .git
-rw-rw-r--  1 neec neec  11  1月 14 17:20 foo.txt

$ git status
# On branch master
#
# Initial commit
#
# Untracked files:
#   (use "git add <file>..." to include in what will be committed)
#
#	foo.txt
nothing added to commit but untracked files present (use "git add" to track)
```

先ほど追加した`foo.txt`が現れました。しかしまだこの状態ではステージに登録されていません。ステージに登録するためには明示的に指示をする必要があります。


### stageにファイルを追加する
ステージにファイルを追加するためには、`git add`コマンドを用います。先ほどと表示が変わったのがわかったでしょうか？

```bash
$ git add foo.txt
$ git status
# On branch master
#
# Initial commit
#
# Changes to be committed:
#   (use "git rm --cached <file>..." to unstage)
#
#	new file:   foo.txt
#
```
これでステージ上に登録することができました。


### commitする
ここまでの開発内容を確定するための`commit`と呼ばれる作業を行います。`commit`は「区切り」「セーブポイント」のような物だと思ってください。commitを行うと番号のような物が発番されます。それを元に過去の履歴をたどったり、過去の状態に戻すことが可能になります。

```bash
$ git commit -m 'add foo.txt' foo.txt
[master (root-commit) 6f7f3bd] add foo.txt
 1 file changed, 1 insertion(+)
 create mode 100644 foo.txt
```

`commit`を行うとステージがリセットされ何も登録されていない状態に戻ります。

```bash
$ git status
# On branch master
nothing to commit, working directory clean
```


### pushする
最終的に`commit`した内容をリポジトリへ送信しましょう。送信するためのコマンドは`git push`です。

```bash
$ git push
Counting objects: 3, done.
Writing objects: 100% (3/3), 224 bytes | 0 bytes/s, done.
Total 3 (delta 0), reused 0 (delta 0)
To /home/neec/Desktop/novel.git
 * [new branch]      HEAD -> master
```

これで作業は一連の流れは完了です。
なお`commit`はリポジトリへ送信する前に複数回行い、まとえてpushしてもかまいません。通常リポジトリはサーバなどに置くことがほとんですが、オフライン環境で開発しオンラインになってからまとめて`push`するといったことが可能になります。
