# HTML Basics 
# HTML基础

---

## The Structure of HTML / HTML的基本结构

### tag, node, DOM Tree / 标签，结点，DOM树

The most common token in an HTML file is called "tag". A tag is a sequence in a pair of angle brackets (&lt;&gt;). For example, `<h1></h1><p></p>`. Some tags come in pairs. Between a pair, the one appears without slash (/) is called an opening tag, while the other begins with a slash (/) is a closing tag. Some tags don't have their slash counterparts, and they are non-pair tags. <br/>The structure of an HTML file is a tree, called a DOM tree (DOM = Document Object Model). Nodes in the DOM tree are also called nodes in the HTML file. Usually, a node is (a) what included in a pair of opening&closing tags, or (b) a single non-pair tag, or (c) text without tags.

HTML中最常见的标记叫做标签。标签是用尖括号（&lt;&gt;）括起的一个固定的字符序列，比如`<h1></h1><p></p>`。一些标签是成对的，其中不以斜杠（/）开始的叫做开始标签，以斜杠开始的是闭合标签或结束标签。还有一些标签是不成对的，即不成对标签。<br/>HTML的结构是树状的，称为DOM树，DOM即文档对象模型。树中的结点称为HTML的结点，通常有以下三种构成：a)一对开始和闭合标签包括的东西，b)一个不成对标签，c)一个没有标签的文本。

### tags -- attributes

Almost all tags have their attributes. Attributes are written in the opening tag, splitting by space as `<h1 style="color:blue">`. Note that the value should be in quote marks(a pair of '(apostrophy) is also OK).

### head and body / head & body

An HTML file contains a root node symboled a pair of `<html></html>` tags. This node contains two children, head and body. Head is the node between tags `<head></head>` and body between tags `<body></body>`. HTTP protocol promise that head should be loaded before body. In head part, anything should not be displayed by the browser.

HTML文件通常有一对`<html></html>`括起的根结点，这个结点有两个子结点，头部head和身体body。`<head></head>`间的是头部，`<body></body>`间的是身体。HTTP协议保证头部比身体先加载，头部的东西不会被浏览器显示。

---

## Some Common Tags / 一些常见标签

Many articles and blogs are about this on the Internet, so I will only mention some important tags. / 网上有很多关于这方面的文章，所以我只会挑重点说。

### title 

The tag `<title>` exists in the head part. It will set the page title to be its content. / `<title>`标签存在于头部，会将浏览器的标题设置为它的内容。

### h# for heading

The set of tags `<h1><h2>...<h6>` stands for heading. Generally speaking, browsers will display the content in larger font-size and in bold.  / `<h1><h2>...<h6>`这些是标题。通常来说浏览器会将其渲染为大号字体并加粗。

### p for paragraph

### br for breaking a line, hr for a horizontal rule

### font styles: b, i, em, strong, del, ins...

### table: table, tr, th, td

### 

---

Now comes the most important items. / 接下来是重点

### input

The tag input manages almost every kind of input, including single-line text box, button, option, checkbox and so on.

#### input type="text"

Basic input box. With a single line.

#### input type=""



---

## Character Entity / 字符实体

To avoid the occasion when a &lt; or a &gt; is written as plain text, which we preserved as preserved character, special sequences, called character entities, are used in order to refer to these characters. All character entities begin with an ampersand(&amp;), and end with a semicolon(;).
One kind of character entity is specified by entity name following number sign(#), like &#60;`&#60;` and &#80;`&#80;`. The other one is using entity name, like &lt;`&lt;`(short for less than), &gt;`&gt;`(greater than), space`&nbsp;`(no-breaking space), and &amp;`&amp;`. The annotation `&nbsp;` is useful for continuous space characters(space, \t, \r, \n) in HTML will be interpreted as one only.

为了避免文本中出现的&lt;和&gt;被浏览器识别为标签，我们将其作为保留字符处理，然后使用字符实体表示。字符实体是以&amp;开始，以分号结束的字符序列。
字符实体有两类，一类是用井号加编号表示，如&#60;`&#60;`、&#80;`&#80;`，另一类是使用实体的名称，比如&lt;`&lt;`、&gt;`&gt;`、空格`&nbsp;`和&amp;`&amp;`。由于HTML会把连续的空白字符转换成一个空格，所以`&nbsp;`是很有用的表示方法。