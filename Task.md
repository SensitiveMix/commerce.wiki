# 阶段性需要完善的功能点

## production-detail页面

![](https://bytebucket.org/wechatpla/master/wiki/image/1.png?rev=605b19b9c32057bb07806cedf3595f902c5ec587)

改进描述：
```bash
现在来说, 返回修改类目, 进入修改类目页面原来的旧类目清空了, 是进行修改, 而不是清空. 另外产品发布页面输入的类容在进行修改类目后, 输入的内容全部没了. 
```

建议：
```bash
在前一个页面保存类目的时候，前端存入cookie，在产品详情页面，所有已经填入的值（如果我现在返回去修改类目，再进去详情页此时里面内容是刷新的，如果可以的话可以存入cookie，或者加上类似于history.go(-1)这种方式，让产品详情页面记住刚刚填入的值）
```

## production-detail页面
![](https://bytebucket.org/wechatpla/master/wiki/image/2.png?rev=605b19b9c32057bb07806cedf3595f902c5ec587)

改进描述：
``` bash
销售方式可以选择按件卖也可以按包卖. 如果选择按件卖, 下面的(__/包 是不能输入的.)
另外,产品毛重, 会根据是按件卖还是按包卖, 自动切换成__件/KG, 或者__包/KG.
```


##  production-detail页面
![](https://bytebucket.org/wechatpla/master/wiki/image/3.png?rev=605b19b9c32057bb07806cedf3595f902c5ec587)

改进描述：
```bash
批量操作价格, 目前按批量输入价格10美金, 下面会自动输入到VIP价格. 普通价格默认增加0.5美金, 请在后台某个位置增加可以管理这个普通价格的增加金额, 以后有可能会改成默认增加0.3美金, 或者1.0美金.
还有, 现在如果单独在(TEST)yellow哪里输入20美金, 普通价格是不会自动增加0.5美金的, 可否修改?
颜色分类这里强烈要求可以加入图片, 因为我到时候有很多手机壳是同一类, 但不同款式的, 加入图片, 对客户体验会好很多.
```

建议（todo）：
```bash
这个管理增加金额的页面我会加上去，到时候需要和前端做对接，加入图片我的想法是在输入产品属性的时候，添加图片的选项，到时候你这边加载出来的时候表格有一列可以插入图片），表格最后一列可以删除当前行，这个优先级不高。
```


##  production-detail页面
![](https://bytebucket.org/wechatpla/master/wiki/image/4.png?rev=605b19b9c32057bb07806cedf3595f902c5ec587)
![](https://bytebucket.org/wechatpla/master/wiki/image/5.png?rev=605b19b9c32057bb07806cedf3595f902c5ec587)

改进描述：
```bash
供应商默认值, 默认去掉, 不需要默认是谁, 这样避免错误. 另外增加供应商的时候, 不需要添加人, 需要输入的是供应商名称和供应商位置, 这两样是必须输入的. 另外可以上传供应商名片(这个不是必须要的.). 供应商管理那里一样, 主要需要这3个参数.
```


##  production-detail页面
![](https://bytebucket.org/wechatpla/master/wiki/image/6.png?rev=605b19b9c32057bb07806cedf3595f902c5ec587)

改进描述：
```bash
图片这里, 非常希望你能研究下用拖动形式去改变位置. 麻烦研究下.
```

建议：
```bash
可以研究一个之前敦煌或者是淘宝的这个位置拖动，你先研究研究，如果有困难到时候我去找找有没有这方面的库可以用的。
```


##  production-detail页面
![](https://bytebucket.org/wechatpla/master/wiki/image/7.png?rev=605b19b9c32057bb07806cedf3595f902c5ec587)

改进描述：
```bash
产品备注, 请移动到产品基本属性下面. 希望能增加HTML语言类的进行输入, 就是可以编辑字体那个编辑器. 这样对我来说会方便很多.
```



##  production-detail页面
![](https://bytebucket.org/wechatpla/master/wiki/image/8.png?rev=605b19b9c32057bb07806cedf3595f902c5ec587)

改进描述：
```bash
这里需要改成选择运费模版. 运费模版设置不是在这里的. 运费模版说明如下文说明.
```

建议（todo）：
```bash
把产品详情页的运费模块，复制一份到运费模板页面（运费模板页面路由以及页面已经加好了），具体页面可以模仿敦煌的运费模板页面~~~ 里面有很多细节需要留意，需要有默认模板
```


##  production-detail页面（小包）
![](https://bytebucket.org/wechatpla/master/wiki/image/9.png?rev=605b19b9c32057bb07806cedf3595f902c5ec587)

改进描述：
```bash
运费模块需要在后台单独设立一个模块来设置.
固定设置: 美元汇率输入, 瑞士法郎汇率输入, 欧元汇率输入. (这里关系到整个网站的货币转换问题, 也可以设立在别的地方, 叫货币管理模块.)
创建新运费模版->输入模版名称->选择3种物流方式, 也可以只选择1种或者2种.
选择物流进行小包物流运费设置, 如左图

(小包默认0 KG以上包邮)
(普通物流默认5 KG以上包邮)
(特快物流默认21 KG以上包邮)
```

建议（todo）：
```bash
货币管理模块我会后面会加上，到时候会提供接口给你 运费模板模块调用
```


##  production-detail页面（特快，普快）
![](https://bytebucket.org/wechatpla/master/wiki/image/10.png?rev=605b19b9c32057bb07806cedf3595f902c5ec587)

改进描述：
```bash
物流类设置左图. 关于标准编辑页面的补充. 里面有进入页面可以看到运费数据: 原始数据, 编辑数据. 原始数据就是程序员本身录入的, 编辑数据是我这边可以进行修改. 另外发往的国家, 我可以进行勾选, 无论是在原始数据还是编辑数据里, 我都可以选择哪些国家需要寄往或者不寄往.
```

##  production-detail页面
![](https://bytebucket.org/wechatpla/master/wiki/image/11.png?rev=605b19b9c32057bb07806cedf3595f902c5ec587)

改进描述：
```bash
运费试算器请保留并优化, 最好是试算该模版下的折扣后的买家看到的运费.
```

