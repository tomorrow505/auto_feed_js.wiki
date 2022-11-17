## 已经去掉了，因为会使脚本体积膨胀，并且有网页可以替代。

之前在皮看到过拖拽直接获取mediainfo的，后期应该可以写一个。然后在猫站论坛就有人介绍了，因为要适配几十个站比较犹豫。。。

最近想就直接放在简化MI页面好了，同时看到有人问能不能实现直接截图，这倒是个好想法。那么拖拽直接获取mediainfo和截图就来了。这两个功能托管到简化MI页面。

![image](https://user-images.githubusercontent.com/32202634/180978444-5a905667-97e3-4200-9ece-d27cc582451d.png)

![image](https://user-images.githubusercontent.com/32202634/180978643-320f23e9-e39a-4e8c-ab44-d2fb5e89d2cc.png)

较之以前多了这样一个页面，目前只支持了mkv和mp4，后边可以写其他的。按钮可以选择视频也可以拖拽：

![image](https://user-images.githubusercontent.com/32202634/180979104-0e970495-2f2c-42aa-99a2-d9e3a5d07e3f.png)

选择之后会自动读取mediainfo，截取6张图片（基于video+canvas，貌似不支持4K H265），测试不多不知晓和源图有多大差异，如果截图要求严谨的站点谨慎使用。

然后图片可以点击下载也可以上传到 imgbox 和 imagebam。后续有其他图床会加入进来。

![image](https://user-images.githubusercontent.com/32202634/181018036-f529ffcf-da17-467e-9e2f-873b2d075b67.png)
![image](https://user-images.githubusercontent.com/32202634/181018135-cf4de1c7-ff36-4b2e-83ef-19c474d11637.png)
![image](https://user-images.githubusercontent.com/32202634/181018208-8b9ab77c-cb68-41a6-9f48-b5f94d876b80.png)

