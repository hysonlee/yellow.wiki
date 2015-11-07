# 新增内容

所有内容都放在 `content` 文件夹内，你可以在这更新你的网站。

[iqiniu yellow/images/content-screenshot.png all.m "截图"]

Yellow [安装包](https://github.com/datenstrom/yellow/)自带两个页面。这只是个开始的例子，你可以按你的意愿去修改。在`content`内的所有文件夹对网站都是有效的（可以访问），每个文件夹内有个`page.txt`文本文件或`文件夹名.txt`，你可以添加更多的文本文件。基本上在文件管理器是什么样在你的网站上就是什么样。

文件和文件夹
-------------
导航菜单是由程序根据`content`内结构自动建立的，只有文件夹名称带前缀的才会显示在导航菜单。有前缀的文件夹是**显性页面**，无前缀的文件夹是**隐性页面**，区别就是只有**显性页面**会出现在导航菜单、搜索结果等页面。所有文件和文件夹名称都可以带前缀：

1. 文件夹可以带数字前缀 e.g. `1-home` `2-about`
2. 文件可以带日期前缀用以归类 e.g. `2013-04-07-blog-example.txt`
3. 没有前缀表示没有特殊排序 e.g. `wiki-page.txt`

前缀和后缀会从网站路径中被移除，所以网址看起来会更好些。例如`content/2-about/`这个文件夹，在你网站上的路径是`http://website/about/`；再例如`content/2-about/contact.txt`这个文件在你网站上变成了`http://website/about/contact`。

文本文件
----------
我们来仔细研究下.txt文本文件。用你喜欢的文本编辑器打开`content/1-home/page.txt`，你可以看到页面的setting项和页面内容。你可以在page页头修改`Title`和其他[setting项](https://github.com/datenstrom/yellow/wiki/Yellow-API#meta-data)，这有个范例：

    ---
    Title: Home
    ---
    Your website works!
    
    You can now [edit this page] or use your text editor.

你可以用[Markdown](http://en.wikipedia.org/wiki/Markdown)和[HTML](http://en.wikipedia.org/wiki/HTML)来写页面内容。Markdown是实用且高效的页面编辑工具，在大多数情况下书写的文本就像一份电子邮件，然后它就生成了网页。这有个范例如何格式化文本：

    常规 *斜体* **加粗** `代码`

列一个清单：

    * item one
    * item two
    * item three

[Next: 添加媒体 →](Adding-media)