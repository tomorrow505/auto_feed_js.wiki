GZ站基本上要求IMDB的居多，然后还有一些不一样的地方。

查重之后，每一个影视IMDB大概会对应一个groupid，如果我们想要添加影视IMDB已经存在，那么我们就只能够add format, 也就是比如1080p存在，一般情况下，我们就只能其他分辨率的资源了。而且发布的时候这个groupid会帮我们省略很大一部分需要填写的信息；当然如果一开始IMDB对应资源不存在，我们就需要从头开始。

下边我们以下述几个站点为例进行说明：

### PTP
电影站GZ框架，只接受电影资源，最大的电影库~~
[![19.png](https://www.z4a.net/images/2022/05/03/19.png)](https://www.z4a.net/image/2u1xlf)
脚本默认会勾选Edition Information，需要仔细了解自己的资源的各种信息进行点选；如是否满足如图合集资源；是否属于不同的版本；是否具有一些列出来的特性；如果是个人作品可以勾选personal rip. 如果是Scene，则需要勾选Scene。来源-编码-容器-分辨率与内站大同小异，如果实在吃不准，可以点一下最下方的Preview，然后对应的表格里看一眼。

[![20.png](https://www.z4a.net/images/2022/05/03/20.png)](https://www.z4a.net/image/2u1mwI)

字幕暂时不用勾选，可以点一下最下方的Preview，然后回头再点击Make Changes一般就会自动勾选。
然后资源是否可替代，一般两种，硬字幕或者没有英文字幕。

[![21.png](https://www.z4a.net/images/2022/05/03/21.png)](https://www.z4a.net/image/2u1dOE)

这里看截图，一般截图用vlc 2.1.5版本。尤其是DVD的截图需要对应mediainfo，可以右键检视图片的分辨率与表格的分辨率进行比对。

[![22.png](https://www.z4a.net/images/2022/05/03/22.png)](https://www.z4a.net/image/2u1wcU)

确保没有问题就可以发布了，然后遵循指示重新下载种子就可以做种了~~

### SC
电影站GZ框架，ratioless，有人RSS的赶脚。和KG类似，不要好莱坞宝莱坞等一线片，要小众的。
发布前应该先检索有没有重复，如果电影词条已经存在，点击发布很多信息都会已经填写完成，如果不存在，则脚本会进行填写。以不存在的电影词条为例：
![](https://img.pterclub.com/images/2022/04/26/02.png)
![](https://img.pterclub.com/images/2022/04/26/03.png)
![](https://img.pterclub.com/images/2022/04/26/04.png)
![](https://img.pterclub.com/images/2022/04/26/05.png)
需要注意的就是：
封面我们提供了两个，一个是简介的第一张图片，有可能是豆瓣的，不确定可以preview一下；以及根据imdb爬取的亚马逊的海报；如果想要转到PTP可以配置ptpimg的apikey进行转。
再一个就是截图和mediainfo，截图得全屏起码三张，mediainfo需要完整的mediainfo。还有就是影片描述需要多少字以上，具体的忘记了~~