# 商家相关接口列表
---
| API列表 | 类型 | 描述 | mobileapi |
|:-------------|:-------------|:-------------|:-------|
| [seller_login.index](#) | POST | 商家登陆 | true |
| [seller_logout.index](#) | POST | 商家退出登陆 | true |
| [goods.goods_list](#) | POST | 商家商品列表 | true |
---
## 商家登陆接口（POST）
* URL：seller_login-index.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| seller_name | 用户名 | null |
| password | md5加密后的密码 | MD5在客户端进行 |
| client | 客户端类型 | windows |
---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| seller_name| 用户名 | null |
| store_name| 店铺名称 | null |
| key| 登录令牌 | null |
---
## 商家退出登陆接口（POST）
* URL：seller_logout-index.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| seller_name | 用户名 | null |
| key | 当前登录令牌 | null |
| client | 客户端类型 | windows |
---
##### 返回数据
* 成功 {"code":200,"datas":"1"}
* 失败 {"code":500,"datas":{"error":"错误信息"}}

---
## 商家商品列表接口（POST）
* URL：seller_goods-goods_list.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| key | 当前登录令牌 | null |
| keyword | 商品搜索关键字 | windows |
| search_type | 搜索类型 | 默认0 0-商品名称 1-商家货号 2-商品CommonID |
| goods_type | 商品类型 | 默认online online-在售商品 offline-仓库商品 lockup-禁售商品 |
---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| goods_list | null | goods_commonid 商品CommonID<br>goods_name 商品名称<br>goods_price 商品价格<br>goods_storage_sum 商品库存<br>goods_addtime 商品发布时间<br>goods_image 商品图片URL<br>goods_state 商品状态 0-仓库 1-在售 10-禁售<br>goods_lock 商品锁定 0-未锁 1-已锁 |
---
## 商家订单列表接口（POST）
* URL：seller_order-order_list.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| key | 当前登录令牌 | null |
| order_sn | 订单sn | null |
| buyer_name | 买家名称 | null |
| state_type | 订单类型 | 0-已取消 10-未支付 20-已付款 30-已发货 40-已完成 |
| query_start_date | 下单时间开始 | null |
| query_end_date | 下单时间结束 | null |
| skip_off | 是否跳过已取消订单 | 默认0 0-不跳过 1-跳过 |
---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| order_list | 订单列表数组 | null |
| --order_id | 订单编号 | null |
| --order_sn | 订单sn | null |
| --store_name | 店铺名称 | null |
| --buyer_id |  买家ID | null |
| --buyer_name | 买家名称 | null |
| --add_time | 订单生成时间 | null |
| --goods_amount | 商品总额 | null |
| --order_amount | 订单总额 | null |
| --shipping_fee | 运费 | null |
| --state_desc | 状态描述文字 | null |
| --if_store_cancel | 店铺是否可以取消 | true/false |
| --if_modify_price | 店铺是否可以修改价格 | true/false |
| --if_store_send | 店铺是否可以发货 | true/false |
| --if_lock | 是否锁定中 | true/false |
| --if_deliver | 是否可以查看物流 | true/false |
---
## 商家可用商品分类接口（POST）
* URL：seller_goods_class-class_list.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| key | 当前登录令牌 | null |
| gc_id | 父级分类编号，顶级分类为0 | null |
| deep | 请求分类深度 | 一级-1、二级-2、三级-3 |
---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| class_list | 商家列表数组 | null |
| --gc_id | 分类编号 | null |
| --gc_name | 分类名称 | null |
---
## 商家规格属性接口（POST）
* URL：seller_goods_class-type_info.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| key | 当前登录令牌 | null |
| gc_id | 商品所选分类编号 | null |
---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| type_id | 类型编号 | null |
| spec_list | 规格列表数组 | null |
| --sp_id | 规格编号 | null |
| --sp_name | 规格名称 | null |
| --sp_format | 规格格式 | null |
| --value | 规格值数组 | null |
| ----sp_value_id | 规格值编号 | null |
| ----sp_value_name | 规格值名称 | null |
| ----sp_value_color | 规格值颜色 | null |
| attr_list | 属性数组 | null |
| --attr_id | 属性编号 | null |
| --attr_name | 属性名称 | null |
| --value | 属性值数组 | null |
| ----attr_value_id | 属性值编号 | null |
| ----attr_name_name | 属性值名称 | null |
---
## 商家店铺商品接口（POST）
* URL：seller_store_goods_class-class_list.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| key | 当前登录令牌 | null |
---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| class_list | 商家列表数组 | null |
| --id | 分类编号 | null |
| --name | 分类名称 | null |
| --level | 分类级别 | 1-一级分类 2-二级分类 |
---
## 商家运费模板接口（POST）
* URL：seller_transport-transport_list.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| key | 当前登录令牌 | null |
---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| transport_list | 模板列表数组 | null |
| --id | 模板编号 | null |
| --title | 模板标题 | null |
---
## 商家商品发布接口（POST）
* URL：seller_goods-goods_add.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| key | 当前登录令牌 | null |
| key | 当前登录令牌 | null |
| key | 当前登录令牌 | null |
---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| transport_list | 模板列表数组 | null |
| --id | 模板编号 | null |
| --title | 模板标题 | null |
---