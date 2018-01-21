# 会员相关接口列表
---
| API列表 | 类型 | 描述 |
|:-------------:|:-------------|:-------------|
| [login.index](#) | POST | 会员登录 |
| [login.register](#) | POST | 会员注册 |
| [member_feedback.feedback_add](#) | POST | 意见反馈 |
| [brand.recommend_list](#) | GET | 推荐品牌列表 |
| [logout.index](#) | POST | 会员退出登录 |
| [member_index.index](#) | POST | 会员信息 |
| [member_favorites.favorites_list](#) | POST | 收藏列表 |
| [member_favorites.favorites_add](#) | POST | 收藏添加 |
| [member_favorites.favorites_del](#) | POST | 收藏删除 |
| [member_address.address_list](#) | POST | 地址列表 |
| [member_address.address_info](#) | POST | 地址详细信息 |
| [member_address.address_del](#) | POST | 地址删除 |
| [member_address.address_add](#) | POST | 地址添加 |
| [member_address.address_edit](#) | POST | 地址编辑 |
| [area.area_list](#) | POST | 地区列表 |
| [member_order.order_list](#) | POST | 订单列表 |

---
## 会员登陆接口（POST）
* URL：login-index.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| username | 用户名/手机/邮箱 | null |
| password | 密码 | null |
| password | 客户端类型 | android/WAP/iOS/WeChat |
---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| username | 用户名 | null |
| userid | 用户编号 | null |
| key | 登陆令牌 | null |
---
## 会员注册接口（POST）
* URL：login-register.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| username | 用户名 | null |
| password | 密码 | null |
| password_confirm | 密码确认 | null |
| email | 邮箱 | null |
| client | 客户端类型 | android/WAP/iOS/WeChat |
---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| username | 用户名 | null |
| userid | 用户编号 | null |
| key | 登陆令牌 | null |
---
## 地区列表接口（POST）
* URL：area-area_list.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| area_id | 地区编号 | 为空时默认返回一级分类 |
---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| area_id | 地区编号 | null |
| area_name | 地区名称 | null |
---
## 意见反馈接口（POST）
* URL：member_feedback-feedback_add.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| key | 当前登陆令牌 | null |
| feedback | 反馈内容 | null |
---
##### 返回数据
* 成功 {"code":200,"datas":"1"}
* 失败 {"code":500,"datas":{"error":"错误信息"}}
---
## 推荐品牌列表接口（GET）
* URL：brand-recommend_list.html
##### 请求数据
---
* 无
---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| brand_list | 品牌列表 | brand_id 品牌id<br>brand_name 品牌名称<br>brand_pic 品牌图片 |
---
## 退出登陆接口（POST）
* URL：logout-index.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| username | 用户名 | null |
| key | 当前登陆令牌 | null |
| client | 客户端类型 | android/WAP/iOS/WeChat |
---
##### 返回数据
* 成功 {"code":200,"datas":"1"}
* 失败 {"code":500,"datas":{"error":"错误信息"}}
---
## 会员信息接口（POST）
* URL：member_index-index.html
##### 请求参数
---
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| key | 当前登录令牌 | null |
---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| username | 用户名 | null |
| avator | 用户头像 | null |
| point | 积分 | null |
| predepoit | 预存款 | null |
| available_rc_balance | 充值卡余额 | null |
---
## 收藏列表接口（POST）
* URL：member_favorites-favorites_list.html
##### 请求参数
---
| 接口名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| key | 当前登录令牌 | null |
---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| goods_name | 商品名称 | null |
| goods_image_url | 商品图片地址 | null |
| goods_price | 商品价格 | null |
| fav_id | 收藏编号 | null |
---
## 收藏添加接口（POST）
* URL：member_favorites-favorites_add.html
##### 请求参数
---
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| goods_id | 商品编号 | null |
| key | 当前登录令牌 | null |
---
##### 返回数据
* 成功 {"code":200,"datas":"1"}
* 失败 {"code":500,"datas":{"error":"错误信息"}}
---
## 收藏删除接口（POST）
* URL：member_favorites-favorites_del.html
##### 请求参数
---
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| fav_id | 收藏编号 | null |
| key | 当前登录令牌 | null |
---
##### 返回数据
* 成功 {"code":200,"datas":"1"}
* 失败 {"code":500,"datas":{"error":"错误信息"}}
---
## 地址列表接口（POST）
* URL：member_address-address_list.html
##### 请求参数
---
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| key | 当前登录令牌 | null |
---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| address_list | city_id 城市编号<br>area_id 地区编号<br>area_info 地址<br>address 详细地址<br>tel_phone 固定电话机<br>mob_phone 手机 | null |
---
## 地址详细信息接口（POST）
* URL：member_address-address_info.html
##### 请求参数
---
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| key | 当前登录令牌 | null |
| address_id | 地址编号 | null |
---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| area_info | 地址 | null |
| address | 详细地址 | null |
| tel_phone | 固定电话机 | null |
| mob_phone | 手机 | null |
---
## 地址删除接口（POST）
* URL：member_address-address_del.html
##### 请求参数
---
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| key | 当前登录令牌 | null |
| address_id | 地址编号 | null |
---
##### 返回数据
* 成功 {"code":200,"datas":"1"}
* 失败 {"code":500,"datas":{"error":"错误信息"}}

## 地址添加接口（POST）
* URL：member_address-address_add.html
##### 请求参数
---
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| key | 当前登录令牌 | null |
| true_name | 姓名 | null |
| city_id | 城市编号 | 地址联动的第二级 |
| area_id | 地区编号 | 地址联动的第三级 |
| area_info | 地区信息 | 例如：北京/北京市/丰台区 |
| address | 地址信息 | 例如：东方红大街8号 |
| tel_phone | 电话号码 | null |
| mob_phone | 手机号码 | null |
---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| address_id | 地址ID | null |
---
## 地址编辑接口（POST）
* URL：member_address-address_edit.html
##### 请求参数
---
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| key | 当前登录令牌 | null |
| true_name | 姓名 | null |
| city_id | 城市编号 | 地址联动的第二级 |
| area_id | 地区编号 | 地址联动的第三级 |
| area_info | 地区信息 | 例如：北京/北京市/丰台区 |
| address | 地址信息 | 例如：东方红大街8号 |
| tel_phone | 电话号码 | null |
| mob_phone | 手机号码 | null |
---
##### 返回数据
* 成功 {"code":200,"datas":"1"}
* 失败 {"code":500,"datas":{"error":"错误信息"}}
---
## 地区列表接口（POST）
* URL：area-area_list.html
##### 请求参数
---
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| key | 当前登录令牌 | null |
| area_id | 地区编号 | 为空时默认返回一级分类 |
---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| area_id 地区编号  | 为空时默认返回一级分类 |
| area_name | 地区名称 | null |
---
## 订单列表接口（POST）
* URL：member_order-order_list.html
##### 请求参数
---
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| key | 当前登录令牌 | null |
---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| order_group_list  |  |
| --order_list | 订单列表 | null |
| ----order_id | 订单ID | null |
| ----order_sn | 订单SN | null |
| ----store_name | 店铺名称 | null |
| ----goods_amount | 商品总价 | null |
| ----order_amount | 订单总价 | null |
| ----pd_amount | 预存款支付总价 | null |
| ----shipping_fee | 运费 | null |
| ----state_desc | 状态文字 | null |
| ----payment_name | 支付方式文字 | null |
| ----if_cancel | 是否显示取消按钮 | true/false |
| ----if_receive | 是否显示确认收货按钮 | true/false |
| ----if_lock | 是否显示锁定中状态 | true/false |
| ----if_deliver | 是否显示产品物流按钮 | true/false |
| ----extend_order_goods | 订单商品列表 | null |
| ------goods_name | 商品名称| null |
| ------goods_price | 商品价格 | null |
| ------goods_num | 商品购买数量 | null |
| ------goods_image_url | 商品图片地址 | null |
| --pay_amount | 支付总额 | 该字段存在且大于0时显示支付按钮 |
| --add_time | 订单提交时间 | null |
| --pay_sn | 支付编号 | null |
---