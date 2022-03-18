# 概述
CSS不能單獨使用，必須與HTML或XML一起協同工作。其中，HTML負責確定網頁中有哪些內容，CSS確定以何種外觀(大小、粗細、顏色、對齊和位置)展現這些元素。CSS可以用於設定頁面布局、設定頁面元素樣式、設定適用於所有網頁的全域樣式。

### 包含CSS的XHTML檔案範例
```xml
<?xml version="1.0" encoding="utf-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
               "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="zh">
<head>
    <style type="text/css">
    body{
        background:#fff;
        color:#777;
    }
    h1{
        font-weight:bold;
        font-style:italic;
        font-family:sans-serif;
        color:green;
    }
    </style>
</head>
<body>
    <h1>這個句子用綠色、粗體和斜體字顯示</h1>
    <p>普通字。</p>
    <h1 style="color:red; background:green;">
    這個句子用大的、紅色斜體字在綠色背景上顯示，通用的h1樣式在這裡被取代了。
    </h1>
    <h1 style="color: green;"><strong><em>這個句子用綠色、粗體和斜體字顯示</em></strong></h1>
</body>
</html>
```

# 主要內容
CSS由多組「規則」組成。每個規則由「選擇器」（selector）、「屬性」（property）和「值」（value）組成：
* 選擇器（Selector）：多個選擇器可以半形逗號（,）隔開。
* 屬性（property）：CSS1、CSS2、CSS3規定了許多的屬性，目的在控制選擇器的樣式。
* 值（value）：指屬性接受的設定值，多個關鍵字時大都以空格隔開。
屬性和值之間用半形冒號（:）隔開，屬性和值合稱為「特性」。多個特性間用「;」隔開，最後用「{ }」括起來。

### 選擇器
要針對沒有標籤定義範圍進行樣式設定時，可利用`<div>`與`<span>`標籤。CSS裡現在共有5種基本選擇器（Basic Selectors）和2種偽選擇器。不同選擇器的優先級別和運作效能往往存在差異。以下是選擇器使用範例：
```css
p{
    font-size: 110%;
    font-family: garamond, sans-serif;
}
h2{
    color: red;
    background: white;
}
.highlight{
    color: red;
    background: yellow;
    font-weight: bold;
}
```
在這個例子中有三個選擇器：`p`、`h2`和`.highlight`，`color: red`是一個定義，其中`color`是屬性，`red`是`color`的值。

# 特點
### 優勢
網頁的讀者和作者都可以使用CSS來決定檔案的顏色、字型、排版等顯示特性。CSS最主要的目的是將檔案的內容與顯示分隔開來。這有許多好處：
* 檔案的可讀性加強
* 檔案的結構更加靈活
* 作者和讀者可以自己決定檔案的顯示
* 檔案的結構簡化了

另外，在HTML中：
* 一個整個網站或其中一部分網頁的顯示資訊被集中在一個地方，要改變它們很方便
* 不同的讀者可以有不同的樣式，比如有的讀者需要字型比較大
* HTML檔案本身的範圍變小了，它的結構簡單了，它不需要包含顯示的資訊

### 缺點
CSS明顯的缺點包括：
* 瀏覽器不同的支援
* CSS沒有父選擇器
* 不能明確地指定繼承性
* 垂直控制的局限
* 沒有算術功能
* 缺乏唯一性

# 練習
為了能完全掌握CSS的基本語法，我特意用不同的方式來寫已經內建的東西。

### 例如：用CSS的選擇器功能來設計按鈕
```html
<!DOCTYPE html>

<html>
    <head>
        <title>
            Surprise
        </title>

        <style>
            table, th
            {
                width: 50%;
                border-radius: 100px;
                margin-top: 350px;
                margin-left: auto;
                margin-right: auto;
                border: 10px solid white;
            }

            th
            {
                background-color: orange;
            }

            th:hover
            {
                border: 10px solid red;
            }

            a
            {
                font-size: 100px;
                text-decoration: none;
                color: white;
            }
        </style>
    </head>

    <body>
        <table>
            <th>
                <a href="https://youtu.be/dQw4w9WgXcQ">
                    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Click Me&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
                </a>
            </th>
        </table>
    </body>
</html>
```