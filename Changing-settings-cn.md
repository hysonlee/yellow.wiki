# 更改设置

所有的设置项都位于`system`文件夹内，你可在此调整你的网站。

![截图](images/system-screenshot.png)

其中`config`文件夹放配置文件，`plugins`文件夹放Yellow程序和附加功能，`themes`文件夹放界面设计也就是CSS文件。对这几个文件夹做的修改都将影响整个网站。

配置
----
主配置文件是`system/config/config.ini`，这是个范例：

    Sitename: Anna Svensson Design
    Author: Anna Svensson
    Language: en
    Theme: flatsite

你可以用它定义网站的一些默认设置，对于全新安装的网站，你应该设置`Sitename`、`Author`和`Language`。你可以下载其他[language](https://github.com/datenstrom/yellow-extensions/tree/master/languages "语言翻译")。

当出现故障时你的网站会显示错误页面并提示有[status](http://en.wikipedia.org/wiki/List_of_HTTP_status_codes "HTTP状态码")。常见的文件未找到错误（404页面）在`system/config/page-error-404.txt`进行定义。

扩展
-----
Yellow的安装包不会附带很多功能，这已经是你创建一个网站最核心的内容。如果要添加更多东西，例如添加联络功能或者搜索功能，这有[plugins](https://github.com/datenstrom/yellow-extensions/tree/master/plugins "插件")和[themes](http://demo.datenstrom.se/themes/ "主题")可供下载。

[下一页：如何搭建网站 →](How-to-make-a-website-cn)