- [上传页面头部](#上传页面头部)
- [产品的基本信息](#产品的基本信息)
- [产品的销售信息](#产品的销售信息)
- [产品内容描述](#产品内容描述)
- [标准运费计算器](#标准运算计算器)
- [设置运费](#设置运费)
- [发布产品](#发布产品)
- [参考网站](#参考网站)

## 上传页面头部
当前选择的产品规格，可以是一个或者多个，点击返回类目返回选择类目页面。
 ![头部](https://dn-shimo-image.qbox.me/1M5qcD73p8IFGHOM/image.png!thumbnail)


## 产品的基本信息

* ### 产品的表格，关键词（搜索引擎需要用到关键词）
 ![表格](https://dn-shimo-image.qbox.me/cSGKH9PwE5gVGxNP/image.png!thumbnail)
 ![关键词](https://dn-shimo-image.qbox.me/C2M3l8v4QjclyPgO/image.png!thumbnail)

* ### 产品的基本规范：
 ![基本规范多字段](https://dn-shimo-image.qbox.me/4iB1WhY4ECgoERQs/image.png!thumbnail)

* ### 产品的销售规格
 * [借鉴淘宝商家后台](https://upload.taobao.com/auction/container/publish.htm?catId=150704&itemId=541204159051&draftId=1879664376_1478180662887_5637614643772483)

![宝贝销售规格](https://dn-shimo-image.qbox.me/JOYDGKec39YKHXJB/image.png!thumbnail)
* 产品规格
  * 添加remark

![remark备注](https://dn-shimo-image.qbox.me/AymWIFiKZuAKj9c1/image.png!thumbnail)

## 产品的销售信息

* ### 产品的计量单位


* ### 产品状态
 * 黄色(库存待确认，黄色的感叹号), 
 * 绿色(库存确认可以采购，后台输入供应商信息),
 * 红色(停产) 
> 产品状态后面两个input框，第一个框点击弹出三种颜色，后面有个框是备注
* ![产品状态](https://dn-shimo-image.qbox.me/Kn8rCPedldILeeOa/image.png!thumbnail)

* ### 产品备货期
 * 绿色默认2天,
 * 黄色默认3天.（默认值，点击修改）
>  产品状态后面两个input框，第一个框点击弹出三种颜色，后面有个框是备注，有个与上面不同的是点击绿色，后面remark 默认两天，黄色三天（天数可以修改）

![备货期](https://dn-shimo-image.qbox.me/uKFIZpdSPtMfcr07/image.png!thumbnail)

* 产品价格(待定先不做)
 * VIP价格(VIP客户价格),
 * 普通价格(普通状态默认增加0.50美金), 
 * 市场价格可以默认增加100%的价格显示. (特别注意, 如果这里有多个型号（6，6S）的, 需要都显示出来, 有的型号的价格是相对贵点的, 需要修改, 你可以看到MINI的这个显示+4.41美金.)（多个颜色显示不同价格）

![产品价格](https://dn-shimo-image.qbox.me/I2frLocaoXMJaLNr/image.png!thumbnail)

* 产品的促销价格，产品的促销日期（适用于普通价格和VIP价格，在进行促销的时候，市场价格就不在前台展示了）

## 产品内容描述
* ### 产品图片
 * 后端样式
![产品多图片上传](https://dn-shimo-image.qbox.me/Eg7RoRWKNNotQeYP/image.png!thumbnail)

 * 前端效果：
 ![前端效果](https://dn-shimo-image.qbox.me/hLZWobVKM8k6YVid/image.png!thumbnail)


* ### 视频上传（待定）


## [设置运费](运费模块开发文档)

## 发布产品


# 参考网站：
* [dhgate卖家后台](http://seller.dhgate.com/syi/edit.do?jsversion=20161031&cssversion=20161031&inp_catepubid=009006003)
* [淘宝卖家后台](https://upload.taobao.com/auction/container/publish.htm?catId=150704&itemId=541204159051&draftId=1879664376_1478180662887_5637614643772483)
* [mini前台产品页面](http://www.miniinthebox.com/tough-armor-case-for-iphone-5-5s-assorted-colors_p4579614.html)

# 简介
```bash
运费模块用于前台页面的运费显示以及后台产品录入时运费的估算以及产品物流
```

##1.  产品估算功能点
#### 可以借鉴[dhgate后台](http://seller.dhgate.com/) 
```bash
用户名：sunnoder   密码:abc132   进入点击添加新产品
```
* 第一步，点击标准运费计算器
![money](https://cloud.githubusercontent.com/assets/16094680/20648018/818539f6-b4d6-11e6-8f25-18c084c6032d.png)

* 第二步输入产品的包装信息
![productinfo](https://cloud.githubusercontent.com/assets/16094680/20648077/1b273e00-b4d8-11e6-96f1-44d24c365bd4.png)

* 第三步跳出弹出框
![productalert](https://cloud.githubusercontent.com/assets/16094680/20648103/aa2f822e-b4d8-11e6-8bf8-4b78cdd879bf.png)
```bash
备注：`包装尺寸&包装信息`弹出框的内容可以修改，`送达国家`罗列所有的可送达的国家
```



