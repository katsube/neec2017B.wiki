## 目次
1. [JavaScriptの記述場所](#javascriptの記述場所)
1. [デバッグ方法](#デバッグ方法)
    1. [GoogleChrome](#googlechrome)
        1. [デベロッパーツールの起動](#デベロッパーツールの起動)
        1. [Elements](#elements)
        1. [Console](#console)

## JavaScriptの記述場所
大きく3種類の記述方法があります。

### body内に記述
描画速度を向上させる目的でbodyタグの終了直前に記述することが多いが、body内であればどこに書いても良い。またhead内にも記述できる。
```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
</head>
<body>
  <h1>Hello HTML</h1>

  <script>
    alert('Hello JS');
  </script>
</body>
</html>
```

### タグのイベント属性に記述
最近は推奨されていないが、フォーム部品などに記述することができる。
```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
</head>
<body>
  <h1>Hello HTML</h1>

  <form>
    <button onclick="alert('Hello JS');">ボタン</button>
  </form>
</body>
</html>
```

### 外部ファイルに記述
src属性で外部のJSファイルを読み込める。これもheadやbody内のいずれかに記述することができるが、パフォーマンスの観点からbodyの終了タグ前に記述することが多い。
```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
</head>
<body>
  <h1>Hello HTML</h1>

  <script src="lib.js"></script>
</body>
</html>
```
```javascript
/*
 * lib.js
 */
alert('Hello JS');
```

## デバッグ方法
### GoogleChrome
#### デベロッパーツールの起動
1. デバッグ中に機能拡張がいたずらをしたり、機能拡張のメッセージが表示される場合があるので、機能拡張をOFFにするか[ポータブル版のGoogleChrome](https://portableapps.com/apps/internet/google_chrome_portable)などで行うとトラブルが少ない
1. デベロッパーツールを起動します。メニューから「その他のツール＞デベロッパーツール」とたどる  
![デベロッパーツール](https://github.com/katsube/neec2017B/wiki/image/js_chrome_debug1.png)
1. 以下のような画面になる（表示場所が異なったり、別のウィンドウになっていたり、デフォルトの表示項目が異なる場合もある）  
![デベロッパーツール](https://github.com/katsube/neec2017B/wiki/image/js_chrome_debug2.png)

#### Elements
現在画面に表示されているHTMLなどをツリー状に表示してくれます。JSなどでHTMLを改変した場合は、それ合わせてリアルタイムに表示内容が変わります。  
![デベロッパーツール](https://github.com/katsube/neec2017B/wiki/image/js_chrome_debug3.png)  

また

* タグを一時的に書き換えて表示結果を確認する (保存はされない)
* タグが画面上でどこに位置するか視覚的に表示
* タグにどのようなスタイル(CSS)が指定されているか表示、一時的にON/OFFも

といった充実した機能が含まれています。

#### Console