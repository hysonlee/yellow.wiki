# 如何搭建博客

下面来学习如何用Yellow搭建博客。

## 安装博客

下载并安装[博客](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/blog)插件。

随即可以通过`http://website/blog/`或`http://website/`访问你的博客，这取决于你如何配置你的`content`文件夹，如果你希望博客成为首页，删掉`1-home`文件夹并将blog文件夹更名为`1-blog`。

博客的主配置文件是`system/config/config.ini`，你可以用它定义网站的一些默认设置。对于全新安装的网站，你应该设置`Sitename(网站名)`、`Author(作者)`和`Language(语言)`。你可以下载其他[language](https://github.com/datenstrom/yellow-extensions/tree/master/languages "语言翻译下载")。

博客的视觉设计是由themes（主题）定义的。选一个你喜欢的主题开始或自己新建主题样式。你可以下载其他[themes](http://demo.datenstrom.se/themes/ "主题样式下载")。
 
## 撰写博客

观察下`content`文件夹内，这里的blog文件夹包含了你所有博客页面。打开`2013-04-07-blog-example.txt`文件，你看到的是头部的页面设置项和内容文本，你可以修改`Title`和其他[设置项](Yellow-API-cn#meta-data)。这是个范例：

```
---
Title: 博客标题
Published: 2013-04-07
Author: 作者
Tag: 标签
---
Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod 
tempor incididunt ut labore et dolore magna pizza. Ut enim ad minim veniam, 
quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo. 
```

在`blog`文件夹新建一个.txt文本即可添加一篇新博客。在新页面头部设置好`Published`等信息，日期应该按[YYYY-MM-DD](Yellow-API-cn#date-format)格式填写。发布日期会被用于博客页面的排序。 你可以用`Tag`标签对相似页面进行分组。这是另一个范例：

```
---
Title: Fika咖啡真好喝！
Published: 2013-06-01
Author: 作者
Tag: Example, Coffee
---
Fika is a Swedish custom. It's a social coffee break where people 
gather to have a cup of coffee or tea together. You can have fika with 
colleagues at work. You can invite your friends to fika. Fika is such 
an important part of life in Sweden that it is both a verb and a noun. 
Do you fika?
```

现在我们用[Youtube插件](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/youtube "墙内用户就算了")来插入一个视频：

```
---
Title: Fika咖啡真好喝！
Published: 2013-06-01
Author: 作者
Tag: Example, Coffee
---
Fika is a Swedish custom. It's a social coffee break where people 
gather to have a cup of coffee or tea together. You can have fika with 
colleagues at work. You can invite your friends to fika. Fika is such 
an important part of life in Sweden that it is both a verb and a noun. 
Do you fika?

[youtube aS52d3hcHfs]
```

希望访客点击博客标题（进入该博客后）再显示视频，你可以在想要打断的位置插入`[--more--]`：

```
---
Title: Fika咖啡真好喝！
Published: 2013-06-01
Author: 作者
Tag: Example, Coffee
---
Fika is a Swedish custom. It's a social coffee break where people 
gather to have a cup of coffee or tea together. You can have fika with 
colleagues at work. You can invite your friends to fika. Fika is such 
an important part of life in Sweden that it is both a verb and a noun. 
Do you fika? [--more--]

[youtube aS52d3hcHfs]
```

## 创建边栏
你的博客支持显示一个边栏，博客边栏会自动出现在所有博客页面，方法是在`blog`文件夹新建`sidebar.txt`文本。这是一个边栏范例：

```
---
Title: 边栏
Status: hidden
---
链接

* [Twitter](https://twitter.com/datenstromse)
* [GitHub](https://github.com/datenstrom)
```

要显示博客相关信息可以使用[快捷键](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/blog#how-to-configure-a-blog)。这是快捷键范例：

```
---
Title: 边栏
Status: hidden
---
最近的

[blogrecent /blog/]

归档

[blogarchive /blog/]
```

访问[Yellow demo](http://demo.datenstrom.se/)网站查看实际效果。

## 博客功能

* **最新博客**：你可以按`Published`排序列出博客页面。
* **标签和作者**：你可以用`Tag`或`Author`筛选出相关博客页面
* **移动友好**：你的网站同时兼容移动设备和台式电脑
* **搜索友好**：你的网站支持搜索引擎和简洁链接
* **无数据库**：一切只是文件和文件夹。

## 高级功能

* [如何给博客添加评论功能](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/disqus)
* [如何给博客添加搜索功能](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/search)
* [如何给博客添加联系页面](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/contact)
* [如何给博客添加Feed订阅](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/feed)
* [如何使用页面草稿](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/draft)

[下一页：如何搭建Wiki →](How-to-make-a-wiki-cn)