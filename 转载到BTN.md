BTN，世界剧集第一站，丰富度不言而喻，ratioless的一个站点。保种可获得大量积分，但是本地上传不太好获取。可能发布会是一个比较好的途径，尤其是还能够快速赚取snatch升级。

首先，这部分代码还没有集成公开，所以需要每次在脚本更新后添加依赖：将以下语句放到userscript自定义内容里。

`// @resource     uploadbtn https://gitee.com/tomorrow505/auto-feed-helper/raw/master/upload_btn.js`

然后进入设置页面就可以勾选BTN进行转载了。BTN剧集以TVDB为数据库，所以要么源网站有TVDBID，要么自己能够访问获取最好。但是一般0day命名也是跟TVDB命名重合的，所以能够自动填充很多内容。

下面简单举几个内外站转载的例子。

## AVZ
AVZ是极好的，亚洲剧集基本不属于英语，很少有人抢发。所以一般都能够搬运，起码我完成的时候是这样，后续就不得而知了~
例子1：
![image](https://user-images.githubusercontent.com/32202634/182556115-246c4b89-30bb-45c8-80f0-bcc45ff4f174.png)
![image](https://user-images.githubusercontent.com/32202634/182556256-b1f8b16e-f961-4f10-8968-43f26bf4db6d.png)
因为自带TVDB的ID，所以根据TVDB检索更换了名字，同时获取了对应的季数，选择季数之后又有对应的集数可以选。按BTN规则，命名如果包含国名如KR，年份如2022,也是需要在release name加上的，这里辅助发布做了一些规范。
![image](https://user-images.githubusercontent.com/32202634/182563740-ca6fd991-223b-4352-a6aa-fe7d58e9a633.png)
其实这里只需要剧集名称和季数集数对了就没问题，全季就如S01,单集就如S01E23。点击Get Info之后跳转如下：如果命名错误是会有auto fail的提示的。
![image](https://user-images.githubusercontent.com/32202634/182564274-632dcb93-238d-4c34-8d0b-b2bd96d497c6.png)
![image](https://user-images.githubusercontent.com/32202634/182565211-046bdaa9-6f80-4e40-af6b-526dc7cf534d.png)

因为AVZ也是单集或者单季模式，不需要自己制作种子，种子会自动加载；mediainfo也是完整的。不过命名需要符合规范，如：
`CSI.Miami.S10E09.720p.WEB-DL.DD5.1.H.264-NFHD`，其中比较注意的就是声道数得加上，声音编码得在视频编码前边。这些在代码里都有体现。
因为AVZ的mediainfo也是完整的，所以基本上只要点击一下辅助发布，就会填充完基本所有内容，如果国家没有选上，还有三个快速备选china,hongkong和south korea。
点完辅助发布之后基本上如下图就可以发布了：
![image](https://user-images.githubusercontent.com/32202634/182566119-db956dc4-352e-44e4-a3db-2b014bc6d489.png)
例子2：
韩国很多死长死长的综艺，分了很多季，然后还有S2022，如running man.
![image](https://user-images.githubusercontent.com/32202634/182566453-a2007ae7-c54d-430f-bd5f-6f5129f01a07.png)
![image](https://user-images.githubusercontent.com/32202634/182566605-7cbd8943-2485-4d1a-991a-5af30018e612.png)
如图便是自动获取了TVDB的季数匹配上了最新一季，然后加上了S2022。

## 内站全集-以PTer为例
国内也有一些剧集，可以匹配上TVDB数据库的，也可以发布，以《一起同过窗》为例：
![image](https://user-images.githubusercontent.com/32202634/182567634-b7fefadb-6b53-452f-9f0d-7d4027294609.png)
![image](https://user-images.githubusercontent.com/32202634/182567799-22bbd92d-1131-4c53-a6c2-5b76f1296a2c.png)
因为内站没有TVDB，所以使用了TMDB做中转，可以查询TVDBID，这也就需要提前配置好TMDB的apikey，并且需要IMDB作为起始查询点。
![image](https://user-images.githubusercontent.com/32202634/182568168-ff844c45-7ea2-4ea6-bdf0-b90920a1d81e.png)
查询后发现该剧集在TVDB一共有三季，但是剧集第三季集数没有确定，默认为E00到E50，可以选择之后自行添加上。
![image](https://user-images.githubusercontent.com/32202634/182568528-1765f2dc-d90a-48cc-912d-1b32c5c97f41.png)
如果我们选择第一季则发现可以选择01-34集，同时该剧集名称是以CN作为区别的，所以也得加上。点击Get Info之后即可跳转。这里不做说明了。

## 内站单集，以柠檬为例
同时第三季在更新，我们以柠檬的单集为例：
![image](https://user-images.githubusercontent.com/32202634/182569357-3ecbd151-ada7-4c9f-9b5b-d5c29d8aa34d.png)
![image](https://user-images.githubusercontent.com/32202634/182569552-10dd6e3c-b821-40a6-9ebc-bf1f29e79295.png)
跳转后我们发现没有IMDB，所以不能直接获取TVDB的剧集名称，但是恰好这部剧集名称跟图中有区别。我们点击直接跳转检索获取TVDB的id。
![image](https://user-images.githubusercontent.com/32202634/182569885-e18285ec-78ac-422e-95af-86de85fabd3b.png)
然后复制填入剧集ID那里点击获取TVDB信息：
![image](https://user-images.githubusercontent.com/32202634/182570051-f80d2ead-a5fe-46ba-8076-d66d2be8f467.png)
此时名称已经改过来了，然后季数也对的上，但是集数就得自己调整为想要发布的集数了，以05为例。
![image](https://user-images.githubusercontent.com/32202634/182570308-828333d3-3e87-4a7c-993f-6619dc685f1e.png)
选中之后release name也会跟着变。点击Get Info之后发现，mediainfo不完全，种子也加载有误，这些需要自己准备。盒子或者本地都应该有工具。
此时的步骤是：重新加载自己制作的种子->完善mediainfo（可以拖拽txt文档，搭配洗种工具使用）->点击辅助发布->手动选择国家为China->发布。

这里只是提供了一个发布流程参考，具体的还是需要参透发布规则才行。