## 目次
1. [CSSの記述場所](#cssの記述場所)
1. [idとclass](#idとclass)

## CSSの記述場所
大きく3種類の記述方法があります。

### head内で指定する
```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
  <style>
    h1{
      color: red;
    }
  </style>
</head>
<body>
  <h1>Hello HTML</h1>
</body>
</html>
```

### style属性で指定
この方法は推奨されません。
```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
</head>
<body>
  <h1 style="color:red;">Hello HTML</h1>
</body>
</html>
```

### 別ファイルに記述し読み込む
```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
  <link href="style.css" rel="stylesheet">
</head>
<body>
  <h1>Hello HTML</h1>
</body>
</html>
```

```css
/* style.css */
h1{
  color: red;
}
```



## idとclass
