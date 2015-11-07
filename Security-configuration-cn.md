# 安全配置

以下是如何设置一个安全性更高的网站。

## 安全连接

打开`system/config/config.ini`并修改`WebinterfaceServerScheme: https`。

如果你用浏览器在线编辑你的网站，开启安全连接使你的浏览器通过一个安全通道([HTTPS](https://zh.wikipedia.org/wiki/%E8%B6%85%E6%96%87%E6%9C%AC%E4%BC%A0%E8%BE%93%E5%AE%89%E5%85%A8%E5%8D%8F%E8%AE%AE))进行通信，这可以保护你的登录信息，例如通过公共无线网([WiFi](https://zh.wikipedia.org/wiki/Wi-Fi))上网时。

这需要你的服务器支持TLS/SSL并有效认证。

## 安全模式

打开`system/config/config.ini`并修改`ParserSafeMode: 1`。

如果你是多人编辑同一网站，开启安全模式使网站只支持Markdown文本格式，这可以帮助你的网站免受跨站脚本([XSS](https://en.wikipedia.org/wiki/Cross-site_scripting))的攻击，但同时页面内容的[HTML](http://en.wikipedia.org/wiki/HTML)和[JavaScript](http://en.wikipedia.org/wiki/JavaScript)会被禁用。

你可以在[Yellow demo](http://demo.datenstrom.se/)网站测试安全模式。

## 安全功能
* **仅限HTTPS连接**：你可以在服务器开启安全连接
* **HTML过滤器**：你可以在页面内容禁用HTML和JS脚本
* **链接过滤器**：你可以限定链接协议为http/https/ftp/mailto
* **安全登录**：密码默认通过bcrypt加密保存
* **没有默认登陆**：出于安全考虑没有默认用户账号

[下一页：Web服务器配置 →](Web-server-configuration-cn)