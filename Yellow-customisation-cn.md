# Yellow定制化

开发者可以对Yellow进行定制化。  
（译者注：因该页技术性更强，且作者频繁更新，强烈建议[阅读原版](https://github.com/datenstrom/yellow/wiki/Yellow-customisation)）

插件
-------
为你的网站增加更多的插件和功能。Yellow的安装包不会附带很多功能，这已经是你创建一个网站最核心的内容。如果要添加更多东西，例如添加联络功能或者搜索功能，这有更多[plugins](https://github.com/datenstrom/yellow-extensions/tree/master/plugins "插件")可供下载。 

主题
------
网站的视觉设计是由主题定义的，针对任意页面有一个默认主题。在页面头部的设置项可以定义不同主题，例如`Theme: flatsite`使用的是`system/themes/flatsite.css`主题文件，否则，Yellow会检测是否有与该文件夹同名的主题文件。

选一个你喜欢的主题开始，也可以下载其他[主题](http://demo.datenstrom.se/themes/)。

模板和snippet
----------------------
你的网站功能由模板定义，针对任意页面有一个默认模板。在头部的设置项可以为页面定义不同模板，例如`Template: default`使用的是`system/themes/templates/default.html`模板文件文件。否则，Yellow会检测是否有与该文件夹同名的模板文件。这是个范例：

    <?php $yellow->snippet("header") ?>
    <?php $yellow->snippet("content-sidebar") ?>
    <?php $yellow->snippet("content-main") ?>
    <?php $yellow->snippet("footer") ?>

Snippet是你网站的基石，它们是一小段代码。当然你可以把所有功能都扔进一个文件里，但是如果把相应功能分割成snippet（片段）并且片段代码在之后可以复用，这会显得更实用高效*（译者注：可以理解为插件是实现额外功能的PHP函数或算法；模板是负责html输出的框架；snippet是辅助插件实现html输出的一小段可复用的代码）*。例如`system/themes/snippets/content-main.php`这个snippet负责显示页面标题和内容：

    <div class="content main">
    <h1><?php echo $yellow->page->getHtml("titleContent") ?></h1>
    <?php echo $yellow->page->getContent() ?>
    </div>

使用[Yellow API](Yellow-API-cn)可以开发你自己的专属代码，可以先看看现有的[snippets](https://github.com/datenstrom/yellow/tree/master/system/themes/snippets)。

定制导航菜单
-----------------
导航菜单是人们第一个想去改动的地方。第一阶页面会创建一个默认导航栏，在页面头部的设置项可以定义不同的导航样式，例如
`Navigation: navigation`使用的是`system/themes/snippets/navigation.php`这个文件，以下是可选项：  

`navigation` = 以第一阶页面作导航  
`navigation-tree` = 下拉菜单  
`navigation-search` = 导航栏带[搜索框](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/search)  
`navigation-sidebar` = 边栏导航 

当然你也可以修改导航snippet，这是在导航栏插入外链的范例：

```
<?php $pages = $yellow->pages->top() ?>
<?php $yellow->page->setLastModified($pages->getModified()) ?>
<div class="navigation">
<ul>
<?php foreach($pages as $page): ?>
<li><a<?php echo $page->isActive() ? " class=\"active\"" : "" ?> href="<?php echo $page->getLocation() ?>"><?php echo $page->getHtml("titleNavigation") ?></a></li>
<?php endforeach ?>
<li><a href="https://twitter.com/datenstromse">Twitter</a></li>
<li><a href="https://github.com/datenstrom">GitHub</a></li>
</ul>
</div>
<div class="navigation-banner"></div>
```

[下一页：Yellow API →](Yellow-API-cn)