# 標記
HTML標記包含標籤（及其屬性）、基於字元的資料類型、字元參照和實體參照等幾個關鍵部分。
HTML標籤是最常見的，通常成對出現，比如`<h1>`與`</h1>`。
這些成對出現的標籤中，第一個標籤是開始標籤，第二個標籤是結束標籤。
兩個標籤之間為元素的內容，有些標籤沒有內容，為空元素，如`<img>`。

### 以下是一個經典的Hello World程式的例子：
```html
<!DOCTYPE html>
<html>
  <head>
    <title>This is a title</title>
  </head>
  <body>
    <p>Hello world!</p>
  </body>
</html>
```

# 元素
HTML文件由巢狀的HTML元素構成。它們用HTML標籤表示，包含於尖括號中，如`<p>`。
在一般情況下，一個元素由一對標籤表示：「開始標籤」`<p>`與「結束標籤」`</p>`。元素如果含有文字內容，就被放置在這些標籤之間。
在開始與結束標籤之間也可以封裝另外的標籤，包括標籤與文字的混合。這些巢狀元素是父元素的子元素。

### HTML文件的頁首：`<head>...</head>`
```html
<head>
  <title>The Title</title>
</head>
```

### 標題：HTML標題由`<h1>`到`<h6>`六個標籤構成，字型由大到小遞減：
```html
<h1>Heading level 1</h1>
<h2>Heading level 2</h2>
<h3>Heading level 3</h3>
<h4>Heading level 4</h4>
<h5>Heading level 5</h5>
<h6>Heading level 6</h6>
```

### 段落：
```html
<p>第一段</p>  <p>第二段</p>
```

### 換行：`<br>`。`<br>`與`<p>`之間的差異是br換行但不改變頁面的語意結構，而p部分的頁面成段。
```html
<p>這是<br>一個<br>使用換行<br>段落</p>
```

### 連結：使用`<a>`標籤來建立連結。href屬性包含連結的URL位址。
```html
<a href="https://zh.wikipedia.org/">中文維基百科的連結！</a>
```

### 注釋：
```html
<!-- This is a comment -->
```

# 屬性
大多數元素的屬性以「名稱-值」的形式成對出現，由「=」分離並寫在開始標籤元素名之後。值一般由單引號或雙引號包圍，有些值的內容包含特定字元，在HTML中可以去掉引號（XHTML不行）。不加引號的屬性值被認為是不安全的。有些屬性無需成對出現，僅存在於開始標籤中即可影響元素，如`img`元素的`ismap`屬性。

### 許多元素存在一些共通的屬性：
* `id`屬性為元素提供了在全文件內的唯一標識。它用於辨識元素，以便樣式表可以改變其表現屬性，指令碼可以改變、顯示或刪除其內容或格式化。對於提姆加到頁面的URL，它為元素提供了一個全域唯一標識，通常為頁面的子章節。例如，ID "屬性"對於`https://zh.wikipedia.org/wiki/HTML#属性`
* `class`屬性提供一種將類似元素分類的方式。常被用於語意化或格式化。例如，一個HTML文件可指定類`<class="標記">`來表明所有具有這一類值的元素都從屬於文件的主文字。格式化後，這樣的元素可能會聚集在一起，並作為頁面註腳而不會出現在HTML代碼中。類屬性也被用於微格式的語意化。類值也可進行多聲明。如`<class="標記 重要">`將元素同時放入`標記`與`重要`兩類中。
* `style`屬性可以將表現性質賦予一個特定元素。比起使用`id`或`class`屬性從樣式表中選擇元素，「style」被認為是一個更好的做法，儘管有時這對一個簡單、專用或特別的樣式顯得太繁瑣。
* `title`屬性用於給元素一個附加的說明。 大多數瀏覽器中這一屬性顯示為工具提示。
* `lang`屬性用於辨識元素內容的語言，它可能與文件的主要語言不同。例如，在中文文件中：
```html
<p>法语<span lang="fr">c'est la vie</span>在法国的应用很普遍，意为“这就是生活” 。<p>
```

# 練習
為了能完全掌握HTML的基本語法，我特意用不同的方式來寫已經內建的東西。

### 例如：用HTML的`<table>`元素來設計按鈕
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