## 目次
1. [HelloWorld](#helloworld)
1. [タイトルと段落](#タイトルと段落)
    1. [タイトル](#タイトル)
    1. [段落](#段落)
1. [リスト](#リスト)
1. [テーブル](#テーブル)

## HelloWorld
```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
</head>
<body>
  <h1>Hello HTML</h1>
</body>
</html>
```

## タイトルと段落

### タイトル
h1〜h6要素は文章中のタイトルを表す。フォントサイズを指定するものではない点に注意（見栄えはCSSなどで変更する）。
```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
</head>
<body>
  <h1>Hello HTML</h1>
  <h2>Hello HTML</h2>
  <h3>Hello HTML</h3>
  <h4>Hello HTML</h4>
  <h5>Hello HTML</h5>
  <h6>Hello HTML</h6>
</body>
</html>
```

### 段落
```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
</head>
<body>
  <h1>Hello HTML</h1>
  <p>段落はp要素で記述します。</p>
</body>
</html>
```

## リスト
```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
</head>
<body>
  <h1>Hello HTML</h1>
  <p>段落はp要素で記述します。</p>

  <h2>リストの種類</h2>
  <h3>順序に意味を持たない</h3>
  <ul>
    <li>りんご</li>
    <li>バナナ</li>
    <li>パイナップル</li>
  </ul>

  <h3>順序に意味を持つ</h3>
  <ol>
    <li>りんご</li>
    <li>バナナ</li>
    <li>パイナップル</li>
  </ol>

</body>
</html>
```

以下のように入れ子にすることもできます。
```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
</head>
<body>

  <ul>
    <li>りんご</li>
    <li>
      <ul>
        <li>ぶどう(種なし)</li>
        <li>ぶどう(種あり)</li>
        <li>マスカット</li>
      </ul>
    </li>
    <li>パイナップル</li>
  </ul>

</body>
</html>
```

## テーブル
```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
</head>
<body>

  <table>
  <tr>
    <th>No</th>
    <th>名前</th>
    <th>HP</th>
    <th>AT</th>
  </tr>
  <tr>
    <td>1</td>
    <td>スライム</td>
    <td>10</td>
    <td>3</td>
  </tr>
  <tr>
    <td>2</td>
    <td>ドラキー</td>
    <td>18</td>
    <td>6</td>
  </tr>
  </table>

</body>
</html>
```
