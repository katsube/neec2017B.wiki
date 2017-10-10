## 目次
1. [起動方法](#起動方法)
    1. [起動状況を確認する](#起動状況を確認する)
1. [ブラウザからWebサーバへアクセス](#ブラウザからwebサーバへアクセス)
    1. [ファイルの設置](#ファイルの設置)
    1. [ブラウザの起動](#ブラウザの起動)
    1. [ブラウザからサーバへアクセス](#ブラウザからサーバへアクセス)
1. [WindowsからLinux上のApacheへアクセス](#windowsからlinux上のapacheへアクセス)

## 起動方法
### 起動状況を確認する
```bash
[neec@localhost ~]$ sudo systemctl status httpd.service
[sudo] password for neec: 
● httpd.service - The Apache HTTP Server
   Loaded: loaded (/usr/lib/systemd/system/httpd.service; disabled; vendor preset: disabled)
   Active: inactive (dead)
     Docs: man:httpd(8)
           man:apachectl(8)
```
Activeの項目が`inactive (dead)`となっている場合は起動していない。

### 起動する
実行しても特に結果は表示されない。何らかの問題が発生した場合にのみメッセージが表示される。
```bash
[neec@localhost ~]$ sudo systemctl start httpd.service
```

実際に起動したか先ほどのコマンドを実行して確認する。Activeの項目が`active (running)`となっており無事起動できた。
```bash
[neec@localhost ~]$ sudo systemctl status httpd.service
● httpd.service - The Apache HTTP Server
   Loaded: loaded (/usr/lib/systemd/system/httpd.service; disabled; vendor preset: disabled)
   Active: active (running) since 火 2017-10-10 20:14:31 JST; 7s ago
     Docs: man:httpd(8)
           man:apachectl(8)
 Main PID: 10129 (httpd)
   Status: "Processing requests..."
   CGroup: /system.slice/httpd.service
           ├─10129 /usr/sbin/httpd -DFOREGROUND
           ├─10180 /usr/sbin/httpd -DFOREGROUND
           ├─10182 /usr/sbin/httpd -DFOREGROUND
           ├─10183 /usr/sbin/httpd -DFOREGROUND
           ├─10184 /usr/sbin/httpd -DFOREGROUND
           └─10186 /usr/sbin/httpd -DFOREGROUND
```

psコマンドを使用しプロセスが存在するかでも起動状況を確認できる。
```bash
[neec@localhost ~]$ ps aux | grep httpd
root     10129  0.2  1.5 384036 15684 ?        Ss   20:14   0:00 /usr/sbin/httpd -DFOREGROUND
apache   10180  0.0  0.8 386120  9040 ?        S    20:14   0:00 /usr/sbin/httpd -DFOREGROUND
apache   10182  0.0  0.8 386120  9040 ?        S    20:14   0:00 /usr/sbin/httpd -DFOREGROUND
apache   10183  0.0  0.8 386120  9040 ?        S    20:14   0:00 /usr/sbin/httpd -DFOREGROUND
apache   10184  0.0  0.8 386120  9040 ?        S    20:14   0:00 /usr/sbin/httpd -DFOREGROUND
apache   10186  0.0  0.8 386120  9040 ?        S    20:14   0:00 /usr/sbin/httpd -DFOREGROUND
neec     10273  0.0  0.0 112664   980 pts/0    R+   20:18   0:00 grep --color=auto httpd
```


## ブラウザからWebサーバへアクセス
### ファイルの設置

### ブラウザの起動

### ブラウザからサーバへアクセス


## WindowsからLinux上のApacheへアクセス


