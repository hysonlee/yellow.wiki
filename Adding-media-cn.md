# 添加媒体文件

所有媒体文件都放在`media`文件夹内，你可以在这里存放图片和其他文件。

[iqiniu yellow/images/media-screenshot.png all.m "截图"]

其中`downloads`文件夹存放供下载的文件，`images`文件夹存放图片，对小站而言所有图片放`images`内即可，大站或图片较多可以用多层文件夹。`media`内的所有文件夹和所有文件都可以在你网站访问，你可以创建和自行管理更多的文件（夹）。

图片
------
这里演示如何在页面插入图片。用你喜欢的文本编辑器打开`content/1-home/page.txt`，在页面文本区插入`![image](icon.png)`，现在首页就显示了网站的icon图标。
`![image](icon.png)`显示为`http://website/media/images/icon.png`  
`![image](picture.jpg)`显示为`http://website/media/images/picture.jpg`  

你也可使用[image插件](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/image)来自定义图片尺寸和创建缩略图。
`[image icon.png]`显示为`http://website/media/images/icon.png`  
`[image picture.jpg]`显示为`http://website/media/images/picture.jpg`  

显示不同尺寸的图片

    [image picture.jpg "图片说明" - 64 64]
    [image picture.jpg "图片说明" - 320 200]
    [image picture.jpg "图片说明" - 50%]

视频
------
你可以用[Youtube插件](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/youtube)和[Vimeo插件](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/vimeo)来嵌入视频（墙内就算了，不过可以将插件简单改造成适配Youku）。
`[youtube fhs55HEl-Gc]`显示为`http://www.youtube.com/watch?v=fhs55HEl-Gc`  
`[vimeo 13387502]`显示为`http://vimeo.com/13387502`  

嵌入Youtube视频：

    [youtube fhs55HEl-Gc]
    [youtube fhs55HEl-Gc left 200 112]
    [youtube fhs55HEl-Gc right 200 112]

嵌入Vimeo视频：

    [vimeo 13387502]
    [vimeo 13387502 left 200 112]
    [vimeo 13387502 right 200 112]

[下一页：更改设置 →](Changing-settings-cn)