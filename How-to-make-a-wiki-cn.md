# 如何搭建Wiki

下面来学习如何用Yellow搭建一个Wiki。

## 安装Wiki

下载并安装Yellow [Wiki](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/wiki)插件。

随即可以通过`http://website/blog/`或`http://website/`访问你的Wiki，这取决于你如何配置你的`content`文件夹。如果你希望Wiki成为首页，删掉`1-home`文件夹并将wiki文件夹更名为`1-wiki`。

Wiki的主配置文件是`system/config/config.ini`，你可以用它定义网站的一些默认设置。对于全新安装的网站，你应该设置`Sitename`、`Author`和`Language`。你可以下载其他[language](https://github.com/datenstrom/yellow-extensions/tree/master/languages "语言翻译下载")。

Wiki的视觉设计是由themes定义的。选一个你喜欢的主题开始或自己新建主题样式。你可以下载其他[themes](http://demo.datenstrom.se/themes/ "主题样式下载")。

## 编写Wiki页面

观察下`content`文件夹内，这里的wiki文件夹包含了你所有wiki页面。打开`wiki-page.txt`文件，你看到的是头部的页面设置项和内容文本，你可以修改`Title`和其他[设置项](Yellow-API-cn#meta-data)。这是个范例：

```
---
Title: Wiki标题
Tag: 标签
---
An example wiki page. 

Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod 
tempor incididunt ut labore et dolore magna pizza. Ut enim ad minim veniam, 
quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo. 
```

在`wiki`文件夹新建一个.txt文本即可添加一个wiki页面。在页面头部设置好`Title`等信息，你可以用`Tag`标签对相似页面进行分组。这是另一个范例：

```
---
Title: 如何制作咖啡
Tag: Example, Coffee
---
Coffee is a beverage made from the roasted beans of the coffee plant.

1. Start with fresh coffee. Coffee beans start losing quality immediately 
after roasting and grinding. The best coffee is made from beans ground 
right after roasting. 
2. Brew a cup of coffee. Coffee is prepared with different methods and 
additional flavorings such as milk and sugar. There are Espresso, Filter 
coffee, French press, Moka pot, Turkish coffee and many more. Find out 
what's your favorite.
3. Enjoy.
```

## 创建边栏

你的wiki支持显示一个边栏，wiki边栏会自动出现在所有wiki页面，方法是在`wiki`文件夹新建`sidebar.txt`文本。这是一个边栏范例：

```
---
Title: 边栏
Status: hidden
---
* [Recent changes](/wiki/special:changes/)  
* [Example](/wiki/tag:example/)  
```

要显示wiki相关信息可以使用[快捷键](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/wiki#how-to-configure-a-wiki)。这是快捷键范例：

```
---
Title: 边栏
Status: hidden
---
工具

* [最近修改](/wiki/special:changes/)  
* [Example](/wiki/tag:example/)  
* [Coffee](/wiki/tag:coffee/)

链接

[wikirecent /wiki/ 3]
```

访问[Yellow demo](http://demo.datenstrom.se/)网站查看实际效果。

## Wiki功能

* **最近更改**：你可以按最后修改日期排序列出wiki页面
* **标签和标题**：你可以用`Tag`或`Title`筛选出相关wiki页面
* **移动友好**：你的网站同时兼容移动设备和台式电脑
* **搜索友好**：你的网站支持搜索引擎和简洁链接
* **无数据库**：一切只是文件和文件夹

## 高级功能

* [如何给wiki添加搜索功能](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/search)
* [如何给wiki添加网站地图](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/sitemap)
* [如何给wiki添加联系页面](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/contact)
* [如何生成内容列表](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/toc)
* [如何使用页面草稿](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/draft)

[下一页：如何添加用户账号 →](How-to-add-a-user-account-cn)