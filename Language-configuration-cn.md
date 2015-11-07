# 语言配置

以下是如何设置一个多语言网站。

## 独立页面

方案一是翻译成独立页面。在`system/config/config.ini`文件有定义默认语言，在页面的设置项可以定义不同语言，例如 `Language: en`定义为英语。这是个范例：

```
---
Title: About us
Language: en
---
Birds of a feather flock together.
```

现在将这个页面翻译成德语：

```
---
Title: Über uns
Language: de
---
Wo zusammenwächst was zusammen gehört.
```

现在翻译成法语：

```
---
Title: À propos de nous
Language: fr
---
Oiseaux du même plumage volent ensemble.
```

这有[语言](https://github.com/datenstrom/yellow-extensions/tree/master/languages)可供下载。

## 多语言模式

方案二是开启多语言模式并翻译整个网站。打开`system/config/config.ini`文件爱你并修改`MultiLanguageMode: 1`，在你的`content`文件夹内新建一个`1-en`文件夹，将你之前的所有content文件扔进这个文件夹，现在这就是你网站的默认语言。

![截图](images/multi-language.png)

截图显示的文件夹是`1-en`、`2-de`和`3-fr`，它得到的网址是`http://website/` `http://website/de/` `http://website/fr/` 分别对应英语、德语、和法语。这是另一个配置范例：

![截图](images/multi-language-default.png)

截图显示的文件夹是`1-en`、`2-de`、`3-fr`和`default`，它得到的网址是`http://website/en/` `http://website/de/` `http://website/fr/`，外加一个检测访问者语言的landing page（着陆页）`http://website/`。

设定好内容后，检查下你的网站。你可能想在网站某处显示显示语言选择，例如在[自定义导航菜单](Yellow-customisation-cn#custom-navigation)。这有[语言](https://github.com/datenstrom/yellow-extensions/tree/master/languages)可供下载。

## 语言功能
* **多语言支持**：你可以按不同语言创建页面
* **多用户**：你可以按不同语言创建用户账号
* **着陆页面**：你可以自动检测访问者语言
* **搜索友好**：你的网站支持搜索引擎和简洁链接
* **无数据库**：一切只是文件和文件夹。

[下一页：安全配置→](Security-configuration-cn)