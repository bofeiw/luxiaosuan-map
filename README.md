# 路小算 · 中国高速收费地图

[打开路小算](https://luxiaosuan.risingflame.tech/)

查询高速公路每公里费率、免费路段及桥隧费用，对比一类小客车的路线和预估过路费。
实际费用以收费站结算为准。

## 数据来源

道路、地名及收费站等数据来自 [OpenStreetMap 贡献者](https://www.openstreetmap.org/copyright)，
经 [Geofabrik](https://download.geofabrik.de/asia/china/) 提取。
本仓库中基于 OpenStreetMap 的衍生数据库按 [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) 提供。
底图使用 [OpenFreeMap](https://openfreemap.org/) 和 [OpenMapTiles](https://openmaptiles.org/)。
省界轮廓来自 [geojson-map-china](https://github.com/longwosion/geojson-map-china)。
费率及政策出处见 [费率表](data/rates.json)。

## 位置与分享

定位需要浏览器授权。路线在浏览器中计算，在线地名联想可能向 Photon 提交搜索词和地图中心附近的坐标。
分享路线时链接和二维码包含起终点坐标。涉及个人位置时请谨慎转发。

线上站点仅在无参数的首页使用 [Microsoft Clarity](https://clarity.microsoft.com/) 分析页面访问与交互。
已为起终点输入、搜索建议和分享面板设置内容遮罩。带有路线参数的分享页不加载此脚本。
