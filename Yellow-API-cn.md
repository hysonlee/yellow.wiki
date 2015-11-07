# 开发者API

Yellow有针对开发者的API。  
（译者注：因该页技术性更强，且作者频繁更新，强烈建议[阅读原版](https://github.com/datenstrom/yellow/wiki/Yellow-API)）

概览
--------
有以下对象可用：  

[$yellow->page](#yellow-page)给定访问当前页面  
[$yellow->pages](#yellow-pages)给定从文件系统访问多页面  
[$yellow->files](#yellow-files)给定从文件系统访问文件  
[$yellow->plugins](#yellow-plugins)给定访问插件  
[$yellow->config](#yellow-config)给定访问配置  
[$yellow->text](#yellow-text)给定访问文本字符串  

了解更多关于[事件](#events)、[meta data](#meta-data)、[日期格式](#date-format)、
[debug调试](#debugging)、[信息](#information)。

Yellow page
-----------
以下给定访问当前页面：

**$yellow->page->get($key)**  
返回页面[meta data](#meta-data)  

**$yellow->page->getHtml($key)**  
返回经HTML编码的页面[meta data](#meta-data)  

**$yellow->page->getDate($key, $dateFormat = "")**  
按指定[语言格式](#date-format)返回页面[meta data](#meta-data)  

**$yellow->page->getContent($rawFormat = false)**  
返回页面内容，HTML编码或原始格式

**$yellow->page->getParent()**  
返回基于当前页面的父系页面，如果没有则为NULL

**$yellow->page->getParentTop($homeFailback = true)**  
为当前页面返回顶级页面，如果没有则为NULL

**$yellow->page->getSiblings($showInvisible = false)**  
返回与当前页面同级的[页面集](#yellow-page-collection)

**$yellow->page->getChildren($showInvisible = false)**  
返回基于当前页面的子[页面集](#yellow-page-collection)

**$yellow->page->getFiles($showInvisible = false)**  
为当前页面返回带媒体文件的[页面集](#yellow-page-collection)

**$yellow->page->getPages()**  
为当前页面返回其他[页面集](#yellow-page-collection)

**$yellow->page->getPage($key)**  
返回相关页面

**$yellow->page->getLocation()**  
返回页面绝对路径

**$yellow->page->getUrl()**  
返回带HTTP模式和服务器名称的URL

**$yellow->page->getExtra($name)**  
返回页面附加的HTML数据

**$yellow->page->getHeader($key)**  
返回页面响应头

**$yellow->page->getModified($httpFormat = false)**  
返回页面内容修改日期，Unix时间格式或HTTP格式

**$yellow->page->getLastModified($httpFormat = false)**  
返回最后修改日期，Unix时间格式或HTTP格式

**$yellow->page->getStatusCode($httpFormat = false)**  
返回HTTP状态码，数字或HTTP格式

**$yellow->page->error($statusCode, $pageError = "")**  
响应错误页面

**$yellow->page->clean($statusCode, location = "")**  
响应状态吗，没有页面内容

**$yellow->page->isAvailable()**  
检查页面是否有效

**$yellow->page->isVisible()**  
检查页面是否可见

**$yellow->page->isActive()**  
检查页面是否在当前的请求页内

**$yellow->page->isCacheable()**  
检查页面可否缓存

**$yellow->page->isError()**  
检查页面是否出错

**$yellow->page->isHeader($key)**  
检查响应他是否存在

**$yellow->page->isExisting($key)**  
检查页面[meta data](#meta-data)是否存在

**$yellow->page->isPage($key)**  
检查相关页面是否存在

Yellow page collection
----------------------
以下是可能的页面集：

**$pages->filter($key, $value, $exactMatch = true)**  
按[meta data](#meta-data)筛选页面集  

**$pages->sort($key, $ascendingOrder = true)**  
按[meta data](#meta-data)排序页面集  

**$pages->similar($page, $ascendingOrder = false)**  
按[meta data](#meta-data)相似度排序页面集

**$pages->merge($input)**  
并入页面集

**$pages->append($page)**  
追加到页面集末尾

**$pages->prepend($page)**  
追加到页面集开头

**$pages->limit($pagesMax)**  
限定页面集的页面数量

**$pages->reverse()**  
反向页面集

**$pages->shuffle()**  
随机页面集

**$pages->pagination($limit, $reverse = true)**  
分页页面集

**$pages->getPaginationNumber()**  
返回当前分页页码

**$pages->getPaginationCount()**  
返回最高分页页码

**$pages->getPaginationLocation($pageNumber)**  
返回页面分页中的绝对路径

**$pages->getPaginationPrevious()**  
返回上一分页的绝对路径

**$pages->getPaginationNext()**  
返回下一分页的绝对路径

**$pages->getFilter()**  
返回当前页面筛选器

**$pages->getModified($httpFormat = false)**  
返回页面集修改日期，Unix时间格式或HTTP格式

**$pages->isPagination()**  
检查是否分页

Yellow pages
------------
以下给定从文件系统访问多页面：

**$yellow->pages->find($location, $absoluteLocation = false)**  
从文件系统返回[页面](#yellow-page)，如果未找到这位NULL

**$yellow->pages->index($showInvisible = false, $multiLanguage = false, $levelMax = 0)**  
返回全部页面的[页面集](#yellow-page-collection)

**$yellow->pages->top($showInvisible = false)**  
以第一阶航返回[页面集](#yellow-page-collection)

**$yellow->pages->path($location, $absoluteLocation = false)**  
以路径世系返回[页面集](#yellow-page-collection)

**$yellow->pages->multi($location, $absoluteLocation = false, $showInvisible = false)**  
返回多语言[页面集](#yellow-page-collection)

**$yellow->pages->clean()**  
返回该[页面集](#yellow-page-collection)是空的

Yellow files
------------
以下给定从文件系统访问文件：

**$yellow->files->find($location, $absoluteLocation = false)**  
返回符合媒体文件信息的[页面](#yellow-page)，如果未找到这位NULL

**$yellow->files->index($showInvisible = false, $multiPass = false, $levelMax = 0)**  
返回所有媒体文件的[页面集](#yellow-page-collection) with all media files

**$yellow->files->clean()**  
返回该[页面集](#yellow-page-collection)是空的

Yellow plugins
--------------
以下给定访问插件：

**$yellow->plugins->get($name)**  
返回插件

**$yellow->plugins->getData()**  
返回插件版本号

**$yellow->plugins->getModified($httpFormat = false)**  
返回插件修改日期，Unix时间格式或HTTP格式

**$yellow->plugins->register($name, $class, $version)**  
将插件注册到[事件](#events)

**$yellow->plugins->isExisting($name)**  
检查插件是否存在

Yellow config
-------------
以下给定访问配置：

**$yellow->config->get($key)**  
返回配置

**$yellow->config->getHtml($key)**  
返回HTML编码的配置

**$yellow->config->getData($filterStart = "", $filterEnd = "")**  
返回配置字符串

**$yellow->config->getModified($httpFormat = false)**  
返回配置修改日期，Unix时间格式或HTTP格式

**$yellow->config->isExisting($key)**  
检查配置是否存在

Yellow text
-----------
以下给定访问文本字符串：

**$yellow->text->get($key)**  
返回字符串

**$yellow->text->getHtml($key)**  
返回HTML编码的文本字符串

**$yellow->text->getData($filterStart = "", $language = "")**  
返回文本字符串

**$yellow->text->getDateFormatted($timestamp, $format)**  
返回可读性的日期字符串，[自定义日期](http://php.net/manual/en/function.date.php)格式  

**$yellow->text->getModified($httpFormat = false)**  
返回文本修改日期，Unix时间格式或HTTP格式

**$yellow->text->isLanguage($language)**  
检查语言是否存在

**$yellow->text->isExisting($key, $language = "")**  
检查字符串是否存在

Events
------
以下插件事件可用：

**function onLoad($yellow)**  
处理初始化

**function onRequest($serverScheme, $serverName, $base, $location, $fileName)**  
处理请求

**function onParseMeta($page)**  
处理解析页面[meta data](#meta-data)

**function onParseContentRaw($page, $text)**  
处理页面原始格式的内容解析

**function onParseContentBlock($page, $name, $text, $shortcut)**  
处理自定义模块的页面内容解析

**function onParseContentText($page, $text)**  
处理页面内容解析

**function onParsePage()**  
处理页面解析

**function onExtra($name)**  
处理页面附加HTML数据

**function onUserPermission($location, $fileName, $users)**  
处理更改页面的权限

**function onCommand($args)**  
处理命令

**function onCommandHelp()**  
处理帮助命令

Meta data
---------
以下设置项可用：  

`title` = 页面标题  
`titleContent` = 页面内文标题  
`titleNavigation` = 显示在导航菜单的标题  
`titleHeader` = 用于页面头部的标题  
`description` = 页面描述  
`keywords` = 页面关键词，多个关键词用英文逗号(,)隔开  
`author` = 页面作者，多个用逗号隔开  
`language` = 页面语言  
`theme` = 页面主题  
`template` = 页面模板  
`modified` = 页面修改日期，[YYYY-MM-DD](#date-format)格式  
`published` = 页面发布日期，[YYYY-MM-DD](#date-format)格式  
`tag` = 分类标签，逗号隔开  
`status` = 工作流页面状态  
`navigation` = 页面导航样式  
`sidebar` = 页面边栏  
`redirect` = 重定向新路径或URL  
`robots` = 用于页头的robots元数据  
`sitename` = 用于页头和页脚的网站名  
`parser` = 文本文件解析器  
`pageRead` = 阅读页面的URL地址  
`pageEdit` = URL for editing page  
`pageError` = 错误页面描述  
`pageFile` = 页面文件名  

以下设置项可用于媒体文件：  

`type` = 文件扩展名  
`modified` = 文件修改日期，[YYYY-MM-DD](#date-format)格式  
`pageFile` = 相应页面文件名  

Date format
-----------
以下日期格式可用：  

`YYYY-MM-DD` = 日期以年开始，e.g. `2013-04-07`  
`YYYY-MM-DD HH:MM:SS` = 日期和时间，e.g. `2013-04-07 11:30:00`  

当日期设置为显示时，将被转换为指定语言格式的日期：  

`dateFormatShort` = 短日期，e.g. `April 2013`  
`dateFormatMedium` = 中等日期，e.g. `2013-04-07`或`07.04.2013`  
`dateFormatLong` = 长日期，e.g. `2013-04-07 11:30`   

Debugging
---------
打开`system/plugins/core.php`文件并将第一行修改为`<?php define("DEBUG", 1);`
```
YellowCore::sendPage Content-Type: text/html; charset=UTF-8
YellowCore::sendPage Content-Modified: Fri, 30 Jan 2015 09:30:12 GMT
YellowCore::sendPage Last-Modified: Mon, 02 Feb 2015 13:19:03 GMT
YellowCore::sendPage theme:system/themes/flatsite.css template:blogpages parser:markdown
YellowCore::processRequest file:content/2-blog/blog.txt handler:core
YellowCore::request status:200 location:/blog/
YellowCore::request time:19 ms
```

通过递增debug级别`<?php define("DEBUG", 2);`获取文件系统信息
```
YellowConfig::load file:system/config/config.ini
YellowText::load file:system/config/language-en.ini
YellowUsers::load file:system/config/user.ini
YellowLookup::findFileFromLocation /blog/ -> content/2-blog/blog.txt
YellowPages::scanLocation location:/blog/
YellowLookup::findLocationFromFile /blog/blog-example <- content/2-blog/2013-04-07-blog-example.txt
YellowLookup::findLocationFromFile /blog/blog-example-2 <- content/2-blog/2013-04-22-blog-example-2.txt
YellowLookup::findLocationFromFile /blog/blog-example-3 <- content/2-blog/2013-05-01-blog-example-3.txt
YellowLookup::findLocationFromFile /blog/blog-example-4 <- content/2-blog/2013-05-02-blog-example-4.txt
YellowLookup::findLocationFromFile /blog/blog-example-5 <- content/2-blog/2013-05-03-blog-example-5.txt
YellowLookup::findLocationFromFile /blog/made-for-people <- content/2-blog/2013-05-30-made-for-people.txt
YellowLookup::findLocationFromFile /blog/fika-is-good-for-you <- content/2-blog/2013-06-01-fika-is-good-for-you.txt
```

将debug级别调至`<?php define("DEBUG", 3);`获取最大限度信息
```
Yellow 0.6.1, PHP 5.5.27, Apache/2.4.16 Darwin
YellowConfig::load file:system/config/config.ini
YellowConfig::load key:sitename Yellow
YellowConfig::load key:author Yellow
YellowConfig::load key:language en
...
```

Information
-----------
通过[命令行](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/commandline)你可以查看软件版本和更新：  

`php yellow.php version`

~~~~
Yellow 0.6.1
YellowCommandline 0.6.1
YellowCore 0.6.1
YellowMarkdown 0.6.1
YellowWebinterface 0.6.1
~~~~

你还可以在页面添加一个`[debug]`快捷方式，这有个范例：  

`[debug]`查看Yellow版本和服务器相关信息  
`[debug content]`查看内容配置项相关信息  
`[debug server]`查看服务器配置相关信息  
`[debug version]`查看软件版本信息  

[下一页：Yellow文档 →](Home-cn)