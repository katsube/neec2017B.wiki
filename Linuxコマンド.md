## 目次
1. [ファイル](#ファイル)
    1. [ファイル一覧を表示](#ファイル一覧を表示)
1. [ディレクトリ](#ディレクトリ)
    1. [カレントディレクトリを表示](#カレントディレクトリを表示)
    1. [カレントディレクトリを移動](#カレントディレクトリを移動)
    1. [ホームディレクトリへ移動](#ホームディレクトリへ移動)
    1. [ディレクトリを作成](#ディレクトリを作成)
    1. [ディレクトリを削除](#ディレクトリを削除)
    1. [ディレクトリの名称を変更](#ディレクトリの名称を変更)
    1. [ディレクトリを移動](#ディレクトリを移動)

## ファイル
### ファイル一覧を表示
```bash
[neec@localhost ~]$ ls 
Desktop  Documents  Downloads  Music  Pictures  Public  Templates  Videos

[neec@localhost ~]$ ls -l
合計 0
drwxr-xr-x. 2 neec neec 66 10月  9 21:34 Desktop
drwxr-xr-x. 2 neec neec  6 10月  1  2016 Documents
drwxr-xr-x. 2 neec neec  6 10月  1  2016 Downloads
drwxr-xr-x. 2 neec neec  6 10月  1  2016 Music
drwxr-xr-x. 2 neec neec  6 10月  1  2016 Pictures
drwxr-xr-x. 2 neec neec  6 10月  1  2016 Public
drwxr-xr-x. 2 neec neec  6 10月  1  2016 Templates
drwxr-xr-x. 2 neec neec  6 10月  1  2016 Videos
```

## ディレクトリ
### カレントディレクトリを表示
```bash
[neec@localhost ~]$ pwd
/home/neec
```

### カレントディレクトリを移動
```bash
[neec@localhost ~]$ cd /home
[neec@localhost home]$ pwd
/home
```

### ホームディレクトリへ移動
`cd /home/neec`などとしても良いが、チルダ(~)がホームディレクトリを意味する特別な文字になっている。
```bash
[neec@localhost home]$ cd ~
[neec@localhost ~]$
```

### ディレクトリを作成
```bash
[neec@localhost ~]$ mkdir foobar
[neec@localhost ~]$ ls
Desktop    Downloads  Pictures  Templates  foobar
Documents  Music      Public    Videos
```
`-p`オプションを用いると深い階層も一気に作成することもできる。

### ディレクトリを削除
```bash
[neec@localhost ~]$ rm -r foobar/
```

### ディレクトリの名称を変更
```bash
[neec@localhost ~]$ mv -r foobar1 foobar2
```

### ディレクトリを移動
mvは名称変更だけではなくパスを記述すると、その場所へ移動させることもできる。
```bash
[neec@localhost ~]$ mv -r foobar1 /tmp
[neec@localhost ~]$ ls /tmp
foobar1
```


