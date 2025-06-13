日常下载、发完种子不想要下载种子文件，想要直接推动到qb下载[目前仅支持QB]。

以往PTPP有可以下载的功能，但是可能发种后辅种还需要校验，还有人说有限速需求，所以部署了这样一个功能。版本2.0.9.2及以上可用。

简单介绍下：

配置位置在脚本设置页面<br>
![image](https://github.com/user-attachments/assets/892cc5f4-ecbf-42f7-96a0-c6d12699f3e3)

文件格式为json，命名随意，保存。内容参照如下：
```json
{
    "qbittorrent": {
        "NAS": {
            "url": "http://192.168.31.154:8080/",
            "username": "admin",
            "password": "tomorrow",
            "path": {
                "剧集": "D:\\剧集\\",
                "电影": "D:\\电影\\",
                "音乐": "F:\\音乐\\",
                "盒子": "D\\盒子直播\\"
            }
        },
        "笔记本": {
            "url": "http://127.0.0.1:2021/",
            "username": "admin",
            "password": "tomorrow",
            "path": {
                "剧集": "E:\\电视剧\\",
                "电影": "E:\\电影\\",
                "动漫": "E:\\动漫\\"
            }
        }
    }
}
```
效果如下，每一个tag对应一个路径，机器名随便填，地址为webui地址，然后是账号密码。
![image](https://github.com/user-attachments/assets/5d347173-09b0-4277-a9aa-d5715efb7c0f)
![image](https://github.com/user-attachments/assets/69400250-54a0-4ff8-8d5e-a89f31450ef3)

其中确定表示跳检，取消表示直接下载，误点不想下载了直接刷新页面。
