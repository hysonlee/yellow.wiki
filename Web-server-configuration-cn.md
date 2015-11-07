# Web服务器配置

以下是如何设置不同[Web服务器](http://news.netcraft.com/archives/category/web-server-survey/)。

## Apache

针对[Apache](http://httpd.apache.org)服务器的默认配置。

```apache
<IfModule mod_rewrite.c>
RewriteEngine on

# Yellow dynamic pages

RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^ yellow.php [L]
DirectoryIndex index.html yellow.php
RewriteRule ^(cache|content|system)/ error [L]

# Yellow static pages

RewriteCond %{REQUEST_FILENAME} -f
RewriteRule ^[^\.]+$ - [T=text/html,L]
ErrorDocument 404 /error.html
</IfModule>
```

## Lighttpd

针对[Lighttpd](http://www.lighttpd.net)服务器的一个配置范本。

```ini
index-file.names = ("index.html", "yellow.php")
$HTTP["url"] =~ "^/cache/" {
    url.access-deny = ("")
}
$HTTP["url"] =~ "^/content/" {
    url.access-deny = ("")
}
$HTTP["url"] =~ "^/system/" {
    url.access-deny = ("")
}
url.rewrite-if-not-file = ("^/(.*)$" => "/yellow.php")
```

## Nginx

针对[Nginx](http://nginx.org/)服务器的一个配置范本。

```nginx
server {
    listen 80;
    server_name website.com;
    root /var/www/website/;
    charset utf-8;
    index index.html yellow.php;

    error_page 404 /error.html;

    location /cache {
        rewrite ^(.*)$ /error break;
    }

    location /content {
        rewrite ^(.*)$ /error break;
    }

    location /system {
        rewrite ^(.*)$ /error break;
    }

    location / {
        if (!-e $request_filename) {
            rewrite ^/(.*)$ /yellow.php last;
            break;
        }
    }

    location ~ \.php$ {
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        fastcgi_pass 127.0.0.1:9000;
        fastcgi_index yellow.php;
        include fastcgi_params;
    }
}
```

## 静态页面
你可以通过[命令行](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/commandline)创建静态页面。打开`system/config/config.ini`文件并设置好`ServerScheme`、`ServerName`、`ServerBase`和`ServerTime`。通过插入一个`[debug server]`快捷键到在一个页面中可以查看当前设置。

1. 开启终端窗口
2. 跳转到Yellow安装路径即`yellow.php`所在目录
3. 输入该命令行：`php yellow.php build /var/www/website`

该命令会在`/var/www/website`文件夹下生成一个完整的静态网站。静态网站不再需要Yellow安装程序，大多数网页、博客和Wiki都可以按此生成静态页面。将这个文件夹上传到虚拟主机即可，在需要的时候重新build（生成）一次。

## 缓存页面
通过[命令行](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/commandline)你可以创建页面缓存。打开`system/config/config.ini`文件并设置好`ServerScheme`、`ServerName`、`ServerBase`和`ServerTime`。通过插入一个`[debug server]`快捷键到在一个页面中可以查看当前设置。

1. 开启终端窗口
2. 跳转到Yellow安装路径即`yellow.php`所在目录
3. 输入该命令行：`php yellow.php build`

这样会生成所有页面的缓存，当然你也可以缓存单个页面，这是一个范例：`php yellow.php build cache /blog/blog-example`。要清除缓存输入命令：`php yellow.php clean`。

## Web服务器功能
* **动态页面**：网页在需要时渲染
* **静态页面**：网页可以不要CMS也能提供访问
* **高性能**网页可以通过缓存访问
* **托管友好**：你可以在任何地方托管你的网站
* **无数据库**：一切只是文件和文件夹。

[下一页：Yellow社区→](Yellow-community-cn)