## 添加运费模板接口

### 保存运费模板国家
 Options:

  - `请求路径` : /admin/fee-express-country
  - `请求方法`  : POST
  - `请求参数体`

小包请求参数(Body)：
```bash
{
    "country_name":["china","jack","test"],
    "registered_fee" : 5,
    "expected_delivery" : "1~2",
    "free_ship" : {
        "fee_quantity" : 1.5,
        "fee_status" : true
    },
    "transport_fees" : [ 
        {
            "transport_fee" : 10
        }
    ]
}
```
普快/特快请求参数(Body)：
```bash
{
    "country_name":["america"],
    "registered_fee" : 5,
    "expected_delivery" : "1~2",
    "free_ship" : {
        "fee_quantity" : 1.5,
        "fee_status" : true
    },
     "transport_fees": [{
        "transport_default_quantity":"0~4.9",    
        "transport_default_fee":10,              
        "transport_add_quantity":2,              
        "transport_add_fee":5                               
    },{
        "transport_default_quantity":"4.9~20",   
        "transport_default_fee":10,             
        "transport_add_quantity":2,             
        "transport_add_fee":5                           
    }]
}
```

- 添加成功
```bash
{
  "succeed": true,
  "msg": {
    "countryId": "587c9bd6c59b0a37ca23f766"
  }
}
```

- 添加失败
```bash
{
  "succeed": true,
  "msg":"internal error"
}
```


### 保存运费模板(小包,普快，特快)
 Options:

  - `请求路径` : /admin/fee-template
  - `请求方法`  : POST
  - `请求参数体`
EM:
`POST`{{local}}:3000/admin/fee-express
小包(Body）
```bash
{
    "type": "Parcel",                           //小包(Parcel) 普快(Orindary) 特快(Express)
    "country": ["587c8ec123d20b0fb90677ca",
               "587c8ec123d20b0fb90677cb"]      //模板国家ID
}
```

*  添加成功
```bash
{
  "succeed": true,
  "msg": "add success"
}
```

*  添加失败
```bash
{
  "succeed": false,
  "msg": "internal error"
}
```


##  获取运费模板接口
 Options:

  - `请求路径` : /admin/fee-express
  - `请求方法` : GET
  - `请求参数` : type (?type=Parsel)
EM:
`GET`{{local}}:3000/admin/fee-express type为空获取所有

*  获取成功
```bash
{
  "succeed": true,
  "msg": [
    {
      "_id": "587c97fb69c2f92b9bccd615",
      "type": "Parsel",
      "discount": 10,
      "fuel_cost": 20,
      "__v": 0,
      "country": [
        {
          "_id": "587c9bd6c59b0a37ca23f766",
          "registered_fee": 5,
          "expected_delivery": "1~2",
          "__v": 0,
          "free_ship": {
            "fee_quantity": 1.5,
            "fee_status": true
          },
          "transport_fees": [
            {
              "transport_fee": 10,
              "_id": "587c9bd6c59b0a37ca23f767"
            }
          ],
          "country_name": [
            "china",
            "jack",
            "test"
          ]
        },
        null
      ]
    }
  ]
}
```

* 获取失败
```bash
{
  "succeed": false,
  "msg": "internal error"
}
```

## 运费模板国家接口

 Options:

  - `请求路径` : /admin/country
  - `请求方法`  : GET
  - `请求参数`  type /status
  - `状态` status（true）代表已经被添加，false代表未被添加过
  - `请求类型` （小包:parcel 普快：ordinary 特快：express）

EM：
-   `GET` {{local}}:3000/admin/country?type=express&status=true
```bash
{
  "succeed": true,
  "msg": {
    "templates": [
      {
        "_id": "587c898084b844fe9c015a44",
        "type": "Parcel",
        "discount": 10,
        "fuel_cost": 100,
        "__v": 0,
        "country": [
          {
            "registered_fee": 5,
            "expected_delivery": "1~2",
            "_id": "587c89a284b844fe9c015a4c",
            "free_ship": {
              "fee_quantity": 1.5,
              "fee_status": true
            },
            "transport_fees": [
              {
                "transport_fee": 10,
                "_id": "587c89a284b844fe9c015a4d"
              }
            ],
            "country_name": [
              "china"
            ]
          }
        ]
      }
    ]
  }
}
```
-   `GET` {{local}}:3000/admin/country?type=express（status默认返回为false）
```bash
{
  "succeed": true,
  "msg": [
    {
      "_id": "587bacac1344177a6fd45665",
      "country_en_name": "Philippines",
      "country_area": "",
      "country_status": false,
      "country_code": "PH"
    },
    {
      "_id": "587bacac1344177a6fd45664",
      "country_en_name": "Singapore",
      "country_area": "",
      "country_status": false,
      "country_code": "SG"
    }
    ········
]
```
获取失败
```bash
{
  "succeed": false,
  "msg": "internal error"
}
```

Options:

  - `请求路径` : /admin/country
  - `请求方法`  : PUT
  - `请求参数`  type /code
  - `请求类型` （小包:parcel 普快：ordinary 特快：express）
  - `请求体` {"type":"express","code":["MO","BN","MY"]}

EM:
 -   `PUT` {{local}}:3000/admin/country

Body
 ```bash
{
	"type":"express",
	"code":["MO","BN","MY"]
}

```
修改成功
```bash
{
  "succeed": true,
  "msg": "ok"
}
```
修改失败
```bash
{
  "succeed": false,
  "msg": "internal error"
}
```

