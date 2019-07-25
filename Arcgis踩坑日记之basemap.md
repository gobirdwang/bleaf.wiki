# Arcgis踩坑日记之basemap  
之前项目中用AJA加载底图时候，一般流程是new个WebTiledLayer，然后add到地图中，这样展示上是没有问题的，也支撑了多个项目的正常开展，但细想起来，有两个问题：  
* 无法使用自带的basemap相关函数处理底图，如底图切换等，实现的话还要自己造轮子；  
* 容易造成使用不便，如果对整体设计不了解，会在操作图层时候有困扰（想实现leaflet式的简便配置）；  
* 不利于设计底图切换功能；  
## 基于以上分析，我决定将basemap用起来，大体的思路是这样的：  
1、首先建立basemapLayer；  
2、把basemapLayer的数组初始化进basemap中；  
3、视情况添加到BasemapGallery里面；  
4、通过BasemapToggle来操作底图的切换；  
##  实际编码流程  
参照[这个例子](http://www.xiaobaigis.com/Articles/GIS/basemap_operate-gisapi.html),写出了下面的核心代码：  
```js
// 切片地图
let basemap = new esri.dijit.Basemap({
  id: 'world_topo',
  layers: [new esri.dijit.BasemapLayer({
    type: 'WebTiledLayer',
    url: 'https://${subDomain}.tile.thunderforest.com/cycle/${level}/${col}/${row}.png',
    'subDomains': ['a', 'b', 'c']
  })]
// mapserver
let basemapLayer = new  esri.dijit.BasemapLayer({
  url: "http://sampleserver1.arcgisonline.com/ArcGIS/rest/services/PublicSafety/PublicSafetyBasemap/MapServer"
})
let basemap = new esri.dijit.Basemap({
  layers: [basemapLayer],
  title: '中国'
})
```
有一个很大的问题，使用mapserver作为底图时候，展示是没有问题的，但使用WTL时候，一直报错  
![2019-07-25-09-28-53](http://img.ngnova.com/2019-07-25-09-28-53.png)
查了大量资料，最终在github上找到了说明，反正大意是，esri禁止了除自家地图服务和openstreetmap以外的地图作为底图，我寻思着可能是考虑到版权等原因，具体的看一看[这里](https://github.com/cmv/cmv-app/pull/522)
忙活半天又回到了原点，这里以后要好好研究下，鉴于项目比较忙先用之前的加载方式，这个研究暂时搁置了，如果你跟我踩了同一个坑，希望你今天能有个好心情。