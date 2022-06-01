### 缘由
----
皇后作为国内音乐站的佼佼者，脚本初始就有支持皇后的打算，但是奈何自己发布音乐不多而且音乐站也不多，来来去去也不懂有一些乐理知识，所以一直咕咕咕状态。
前一段时间有一个反馈希望支持皇后柠檬互转，心想就试试吧，然后拉了一个在皇后发布过的学弟进行测试。后来在他那里又了解到了yadg这么个音乐搜索工具。加上之前给蝴蝶组内一个成员写的豆瓣音乐复制脚本，所以基本上还算可以了。

### 发布界面
----
![image](https://user-images.githubusercontent.com/32202634/169241289-476bd863-45fb-44dd-91cc-fabf89db18a6.png)
![image](https://user-images.githubusercontent.com/32202634/169241372-0361dbf4-a9ad-4365-a075-e419ccef2520.png)
![image](https://user-images.githubusercontent.com/32202634/169241440-c2eba196-c204-4ba7-852b-029dd8c4fb01.png)

第一个图红框中就是一个检索工具的集成，因为我不是很懂，但是发布音乐的应该都懂吧。总之就是搜索一下专辑然后点击与自己发布资源匹配的，就会填充一些信息的。

### 转载-jpop测试
----
![image](https://user-images.githubusercontent.com/32202634/169242018-78f127d6-642a-4296-9003-3fbbb6de23a7.png)
上图我们可以发现多了一个海报图片预览，然后其他信息基本上都已经填充完成，不过还是需要自己检查一遍。

![image](https://user-images.githubusercontent.com/32202634/169242167-c0cb3f03-16fa-48cc-9474-5238ad7bf7e9.png)
简介没有，应该是原站就没有。那么我们有两种方案。
1、使用搜索工具，寻找到合适的节点，然后点击Fetch。
![image](https://user-images.githubusercontent.com/32202634/169242918-402f762f-32b2-4b0b-b991-1e76cd0d1231.png)
![image](https://user-images.githubusercontent.com/32202634/169242980-3e5542f1-d5b8-4756-9c89-020c02e239b6.png)
![image](https://user-images.githubusercontent.com/32202634/169243033-962eb769-14ec-4b0d-a952-7869534792d9.png)
2、直接搜索豆瓣
![image](https://user-images.githubusercontent.com/32202634/169243126-a11f3739-364e-4389-b9b7-8862c5d2f345.png)

跳转之后可能还需要调整一下搜索到适合的：

![image](https://user-images.githubusercontent.com/32202634/169243540-56032b1c-8b3d-429e-89b3-5d26b57f6713.png)
![image](https://user-images.githubusercontent.com/32202634/169243663-2225ba4f-2c45-492f-970a-f31bf5e4adc1.png)

复制的信息长这样的：

```
[img]https://img9.doubanio.com/view/subject/m/public/s4522904.jpg[/img]

◎表演者：吉田兄弟
◎专辑类型：Single / Maxi
◎介质：CD
◎发行时间：2005-02-02
◎出版者：ソニーレコード
◎唱片数：1
◎条形码：4988009024998
◎豆瓣评分：9.1/10 from 142 users
◎豆瓣链接：https://music.douban.com/subject/1853869/

◎简介
　　三味線：吉田兄弟／作曲：吉田健一／作曲：井上鑑／編曲：吉田兄弟／編曲：井上鑑

◎曲目
RISING
RISING/DAWN
鼓動 -Inside the Sun Remix
RISING(Complete Mix)
```

如果有简介单纯的没有tracklist：可以直接从文件列表获取，这也是极少数情况吧。
![image](https://user-images.githubusercontent.com/32202634/169242260-3a8fc2f4-2436-44e3-b645-115fe96111d8.png)
![image](https://user-images.githubusercontent.com/32202634/169244391-8c3ce32d-72e4-4e76-8818-3845baac2ce0.png)


### 目前支持转出的站点
+ RED
+ lztr
+ jpop
+ 柠檬音乐
+ OPS
+ 海豚