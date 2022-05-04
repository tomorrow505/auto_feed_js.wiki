KG只接受小众电影资源，不要好莱坞宝莱坞，也有严格的查重机制。

### 查重
以[花与爱丽丝] Hana to Arisu AKA Hana and Alice [2004] by Shunji Iwai为例。首先检查KG是否有此词条及分辨率版本，建议使用imdb查重。
![](https://img.pterclub.com/images/2021/05/03/200cfe382f73cff8c.png)

我们看到没有1080p版本的，正好手头资源是1080p的，所以此种可以转载。
点击从脚本点击转载kg即出现如下画面：
![](https://img.pterclub.com/images/2021/05/03/3e4b30a55e130d2ea.png)

### 重新制作种子
我们需要种子tracker为页面所示的tracker，所以需要自己制作种子或者用工具更改种子tracker，这里不再赘述。

### 发布过程
手动步骤1：如果原种子页面有imdb，那么imdb已经自动填写，我们点击next；
手动步骤2：等待数秒，我们可以看到大部分内容已经自动填写完成。但是仍旧需要仔细检查一遍，最重要的地方就是description里的简介内容，这里爬取的是imdb页面简介，可以自己添加；截图是自动匹配源页面所有图片的url，这里需要去掉海报或者是部分挂掉的截图，如果没有需要自己截图然后点击下方的upload-picture按钮跳转到推荐图床。
![](https://img.pterclub.com/images/2021/05/03/4cba5456be7cbe373.png)

手动步骤3：根据图中的注释，需要检查的是字幕是否正确，然后如果是DVD或者原生原盘需要填写如label，extra等信息，检查得差不多了，点击next;
![](https://img.pterclub.com/images/2021/05/03/53e77b4bc5a710e6d.png)

手动步骤4：然后上传种子点击发布，下载种子进行辅种即可。
![](https://img.pterclub.com/images/2021/05/03/69c566ad57c79fc23.png)
该种子因为too bloated违规被删了。不过流程就是这样咯，哈哈~~

### 注意说明
站内已有与要上传的影片相同分辨率的内容时，无论有没有标trumpable，都要联系一位管理员，私信完整的MediaInfo与三张截图以获取批准进行上传，否则会被直接删除。注意如果是获批内容，一定在简介里标注“Upgrade approved by XXX"，XXX替换为批准的管理员的ID。

另外在选择要上传的影片时，一定先看影片的MediaInfo。
#### 视频部分：
1. Suggested x264 minimum and maximum video bitrate ranges below:
+ SD DVD 1500 - 2500 kbps
+ SD 576p Bluray 2000 - 3500 kbps
+ HD 720p 4000 - 8000 kbps
+ HD 1080p 8000 - 17000 kbps
这是大概的范围，超过或低于太多会被删。

2. Minimum encoding settings for x264 rips from DVD or Blu-Ray:
+ Level High@3.1 (for SD rips), High@4.1 (for HD rips)
+ CABAC must be yes, or cabac=1
+ rc=crf or rc=2pass (no rc=abr which is single pass or Const. Quantizer)
+ trellis=2 (recommended, 1 will be tolerated)
+ merange=16
+ me=umh, me=esa or me=tesa (me=dia and me=hex are not acceptable)
+ subme=9 (recommended, 7 will be tolerated)
+ rc_lookahead=60 (recommended, 40 will be tolerated)
+ bframes=10 (or optimal value) (recommended, 3 will be tolerated)

这些每一项都要满足，注意HD是High@4.1，4会被删除。

#### 音频部分
Allowed audio codecs: FLAC, AAC, DTS, AC3, E-AC3, MP3.
Disallowed audio codec: DTS-HD.

不要有多余的音轨，特殊情况除外：
An English dub alongside an original, non-English audio track is allowed only if there are no English subtitles available. Non-English dubs are generally not allowed (exceptions may apply). Dubs intended by the original producers are accepted.

#### 截图部分
允许PNG和JPG图片格式，但HD内容强制要求截图为PNG。
在使用IPFS的时候，建议一次将封面和截图全部上传，总大小不要超过30MB。PNG会被转换成WebP。
此外如果是MoM，请选择对应的分类。如果本片是MoM的话，已经存在于站内的本作品有可能会被标注出MoM，就不用再去自行寻找。表现为影片左侧图标上有MOM或者OLD MOM字样。

如果是DVD或者是bluray原盘，请参照以往的发布种子来，最重要的就是：label和extras，即发行商和花絮内容。
