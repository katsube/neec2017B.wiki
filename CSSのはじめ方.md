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
タグに対して指定する方法だとページ中の全てのタグが対象になってしまう。特定の箇所だけを指定するには`id`や`class`を使用する。

### id
ページ中の一箇所だけを指定する場合には`id`属性を用いる。idはページ中で重複があってはならない点に注意する。
```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
  <style>
    #orange {
        color: yellow;
    }
  </style>
</head>
<body>
  <h1>フルーツ</h1>
  <h2 id="apple">アップル</h2>
  <h2 id="orange">オレンジ</h2>
  <h2 id="pineapple">パイナップル</h2>
</body>
</html>
```

### class
`id`がただ一箇所を指定するのと異なり、ページ中の複数箇所をまとめて指定する場合には`class`属性を用いる。

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
  <style>
    .description{
        color: gray;
    }
  </style>
</head>
<body>
  <h1>フルーツ</h1>
  <h2>アップル</h2>
  <p class="description">りんごは冬の果物</p>

  <h2>オレンジ</h2>
  <p class="description">オレンジはビタミンCが豊富</p>

  <h2>パイナップル</h2>
  <p class="description">パイナップルは南国発祥の果物</p>
</body>
</html>
```
