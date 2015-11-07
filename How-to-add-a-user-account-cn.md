# 如何添加用户帐号

下面来学习如何给Yellow添加一个用户账号。

## 在线添加用户

你可以在线创建一个用户账号：

1. 前往https://demo.datenstrom.se/tests/new-user
2. 按照说明操作

## 通过命令行添加用户

你可以通过[命令行](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/commandline)来添加用户：

1. 开启终端窗口
2. 跳转到Yellow安装路径即`yellow.php`所在目录
3. 输入该命令行：`php yellow.php user email@example.com horsebattery`  
4. 现在你可以用`email@example.com`和密码`horsebattery`登陆了。

所有用户账号存储在`system/config/user.ini`，该配置文件使用格式`email: password hash, name, language, status, home`。大多数条目应该都能从字面意思理解，其中密码是是用bcrypt加密后保存的，末尾是该用户的主页面。用户无法修改他/她主页面之外的页面。

从Yellow Demo网站看看[配置范例](https://github.com/datenstrom/yellow-demo/blob/master/system/config/user.ini)。

## 用户账号功能
* **多用户**：你可以创建包含邮箱地址和密码的用户账号
* **多语言**：你可以创建不同语言的用户账号
* **主页面**：你可以限制用户账号所能编辑的内容
* **无数据库**：一切只是文件和文件夹

[下一页：语言配置 →](Language-configuration-cn)