# 商品API列表

---

#### 提供了商品以及商品相关的sku，增加，修改功能

| API列表 | 类型 | 描述 | mobileapi |
|:-------------:|:-------------|:-------------|:-------------|
| [goods_class.index](#) | GET | 商品分类 | true |
| [goods.oms_goods_storage](#) | POST | 商品库存 | false|
| [goods.goods_list](#)  | GET | 商品列表 | true |
| [goods.goods_detail](#)  | GET | 商品详细信息 | true |
| [goods.goods_body](#)  | GET | 商品介绍信息 | true | 

## 商品分类接口（GET）
---
| 接口名称 | 类型 | URL |
|:-------------:|:-------------|:-------------|
| [一级分类列表](#) | GET | goods_class-index.html |
| [指定分类类别](#) | GET | goods_class.html-index?gc_id=2 |
---
##### 返回数据
* 一级分类列表：暂无文档
* 指定分类列表：有下级分类返回分类列表，无分类返回'0'

## 商品库存接口（POST）
* url：goods-oms_goods_storage.html
---
##### 请求参数
| 名称 | 类型 | 是否必须 | 描述 |
|:-----------:|:-----------:|:-----------:|:-----------:|
| token | string | 是 | 接口授权(平台获取api_token) |
| goods_id | int | 是 | 商品编号 |
| goods_storage | int | 是 | 商品库存 |
| depot_id | int | 是 | 商品仓库编号 |

##### 返回数据
* {"code":200,"datas":1}
* {'code': 400,'datas': {'error': '错误提示信息'}}
---
## 商品列表接口（GET）
* url：goods-goods_list.html
---
##### 请求参数
| 名称 | 类型 | 描述1 | 描述2 |
|:-----------:|:-----------:|:-----------:|:-----------:|
| key | int| 1-销量 2-浏览量 3-价格 空-按最新发布排序 | 排序方式 |
| order | int | 1-升序 2-降序 | 排序方式 |
| page | int | 10 | 每页数量 |
| curpage | int | 1 | 当前页码 |
| gc_id | int | 1 | 分类编号 |
| keyword | string | 雏菊 | 搜索关键字 |
| barcode | null | null | 商品条形码 |
| b_id | int | 1 | 品牌ID |

* gc_id、keyword、barcode、b_id 四选一不能同时出现
---
##### 返回数据
| 名称 | 描述1 | 描述2 |
|:-----------:|:-----------:|:-----------:|
| goods_id | int| 商品编号 |
| goods_name | string | 商品名称 |
| goods_price | float | 商品价格 |
| goods_marketprice | float | 商品市场价 |
| goods_salenum | int | 销量 |
| evaluation_good_star | int | 评价星级 |
| evaluation_count | int | 评价数 |
| sole_flag | bool | 是否手机专享 |
| group_flag | bool | 是否团购 |
| xianshi_flag | bool | 是否限时折扣 |
| goods_image | string | 图片名称 |
| goods_image_url | string | 图片地址 |
| is_fcode | 1-是 0-否 | 是否为F码商品 |
| is_appoint | 1-是 0-否 | 是否是预约商品 |
| is_presell | 1-是 0-否 | 是否是预售商品 |
| have_gift | 1-是 0-否 | 是否拥有赠品 |
---
## 商品详细信息接口(GET)
* url：goods-goods_detail.html
---
##### 请求参数
| 名称 | 类型 | 是否必须 | 描述 |
|:-----------:|:-----------:|:-----------:|:-----------:|
| goods_id | int | 是 | 商品编号 |
| key | int | 否 | 登录令牌 |

* 登录令牌(可选，如果提交返回是否已经收藏和购物车数量)
---
##### 返回数据
| 名称 | 描述1 | 描述2 | 描述3 |
|:-----------:|:-----------:|:-----------:|:-----------:|
| [goods_info](#) | 商品信息 | null | null |
| [store_info](#)| 店铺信息 | null | null |
| spec_list | 规格列表 | null | null |
| gift_array | 赠品数组 | null | null |
| spec_image | 规格图片 | null | null |
| goods_image| 商品图片 | null | null |
| goods_commend_list| 推荐商品列表 | null | null |
| mansong_info | 满即送信息 | null | null |
| is_favorate | 是否已经收藏 | 请求时需提交key | null |
| cart_count| 购物车数量 | 请求时需提交key | null |
---
## 商品介绍信息接口(GET)
* url：goods-goods_body.html
---
##### 请求参数
| 名称 | 类型 | 是否必须 | 描述 |
|:-----------:|:-----------:|:-----------:|:-----------:|
| goods_id | int | 是 | 商品编号 |

* 登录令牌(可选，如果提交返回是否已经收藏和购物车数量)
---
##### 返回数据
* 请求goods_id关联商品的html信息。
---