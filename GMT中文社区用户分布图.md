GMT 中文用户分布图显示了 GMT 中文用户所在机构在全球范围的分布情况。

## 用户信息

用户信息包含：

1. 机构名称
2. 所在城市
3. 经纬度

用户信息保存在 `content/gmt-chinese-users.json` 。因为 json 文件格式不太友好，所以新增用户时请向 `content/gmt-chinese-users.dat` 加入用户信息，并执行命令 `perl GeoJSON.pl` 将 `gmt-chinese-users.dat` 转换为对应的 `gmt-chinese-users.json` 即可。

`content/gmt-chinese-users.dat` 文件中用户信息格式为：
```
id: 0
lat: 31.8413392
lon: 117.2703752
city: 合肥市
name: 中国科学技术大学 地球和空间科学学院
```
其中 id 依次递增。

## 经纬度信息

经纬度信息一定要通过[谷歌地图](http://www.google.cn/maps)获取。

这是因为根据中国法律，所有地图和实际情况都必须有所偏移，真实的经纬度不能和地图匹配。我们使用的是谷歌地图，所以只能通过谷歌地图获取经纬度。

打开谷歌地图之后，找到自己单位的位置，鼠标点击单位所在位置，右键菜单中点击『这儿有什么？』，网页下方就会出现经纬度信息。
