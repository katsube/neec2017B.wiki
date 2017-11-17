## 目次
1. JavaScriptの記述場所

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
