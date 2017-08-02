GMT 中文用户分布图显示了 GMT 中文用户所在机构在全球范围的分布情况。

要添加新的用户，需要有机构名称、所在城市和经纬度三项信息。其中，经纬度信息一定要通过[谷歌地图](http://www.google.cn/maps)。这是因为根据中国法律，所有地图和实际情况都必须有所偏移，真实的经纬度不能和地图匹配。我们使用的是[谷歌地图](http://www.google.cn/maps)，所以只能通过[谷歌地图](http://www.google.cn/maps)获取经纬度。打开[谷歌地图](http://www.google.cn/maps)之后，鼠标点击一个点，右键菜单中点击『这儿有什么？』，网页下方就会出现经纬度信息。

用户的位置信息保存在 `content/gmt-chinese-users.json`，信息需要添加到这里。因为 json 文件格式不太友好，所以设置了文件 `content/gmt-chinese-users.dat`。可以在这个 dat 文件中添加，然后执行脚本 `GeoJSON.pl` 即可。