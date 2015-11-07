# 如何搭建网站

下面来学习如何用Yellow搭建网站。

## 安装
[下载并安装Yellow](https://github.com/datenstrom/yellow/).  

你的网站是即装即用的。Yellow安装包自带两个页面：`home`和`about`，即前面提到的只是帮助上手的样本。请自行修改，你可以在你的网站中创建更多的文件（夹）。

网站的主配置文件是`system/config/config.ini`，你可以用它定义网站的一些默认设置。对于全新安装的网站，你应该设置`Sitename(网站名)`、`Author(作者)`和`Language(语言)`。你可以下载其他[language](https://github.com/datenstrom/yellow-extensions/tree/master/languages "语言翻译下载")。

网站的视觉设计是由themes（主题）定义的，选一个你喜欢的主题开始或自己新建主题样式。你可以下载其他[themes](http://demo.datenstrom.se/themes/ "主题样式下载")。

## 编写网页
观察下`content`文件夹内，这里都是你的网页。打开`content/1-home/page.txt`文本，可看到的是页面的settings（设置项）和内容文本（译者注：在页面的头部由`---`前后括起来的就是设置项，每一项`setting`又叫`Meta-Data`，你可以在此修改`Title`和其他[设置项](Yellow-API#meta-data)）。这是个范例：

```
---
Title: 首页
---
你的网站工作正常

You can now [edit this page] or use your text editor. 
```

在`home`文件夹新建一个.txt文本即可添加一个新页面，在新页面头部设置好`Title`等信息。要往导航菜单加入新页面，新建一个带数字前缀的文件夹如`03-content`，前缀会被用作导航菜单的排序。你可以在任意的文件夹，这是另一个范例：

```
---
Title: 欢迎访问Yellow演示
---
You can [edit this page]. The documentation gives you more information 
about how to create small web pages, blogs and wikis.
```

现在我们用[image插件](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/image)来插入一张图片：

```
---
Title: 欢迎访问Yellow演示
---
[image yellow.jpg]

You can [edit this page]. The documentation gives you more information 
about how to create small web pages, blogs and wikis.
```

我们来试试在导航菜单中显示不同的标题：

```
---
Title: 欢迎访问Yellow演示
TitleNavigation: 演示
---
[image yellow.jpg]

You can [edit this page]. The documentation gives you more information 
about how to create small web pages, blogs and wikis.
```

你可以在页面顶部添加更多[setting项](https://github.com/datenstrom/yellow/wiki/Yellow-API#meta-data)，这是一个页面的典型设置：  
`Title` = 网页标题  
`TitleNavigation` = 显示在导航菜单的标题  
`Theme` = 页面采用的主题  
`Template` = 页面采用的模板  

## 创建边栏

网站中支持显示边栏，边栏会出现在同一文件夹内的所有页面，方法是在`home`文件夹新建`sidebar.txt`文本。这是一个边栏范例：

```
---
Title: 边栏
Status: hidden
---
链接：

* [Twitter](https://twitter.com/datenstromse)
* [GitHub](https://github.com/datenstrom)
```

访问[Yellow demo](http://demo.datenstrom.se/)网站查看实际效果。

## 网站功能

* **多插件**：你可以创建小型网站、博客和Wiki
* **多主体**：你可以在页面中使用不同样式设计
* **移动友好**：你的网站同时兼容移动设备和台式电脑
* **搜索友好**：你的网站支持搜索引擎和简洁链接
* **无数据库**：一切只是文件和文件夹。

## 高级功能

* [如何给网站添加联系页面](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/contact)
* [如何给网站添加网站地图](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/sitemap)
* [如何给网站添加Feed订阅](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/feed)
* [如何给网站添加搜索功能](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/search)
* [如何使用页面草稿](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/draft)

[下一页：如何搭建博客 →](How-to-make-a-blog-cn)