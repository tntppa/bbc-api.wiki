# 店铺相关接口列表（已停用）
---
| API列表 | 类型 | 描述 | mobileapi |
|:-------------:|:-------------|:-------------|:-------|
| [seller_login.index](#) | POST | 商家登陆 | true |
| [seller_logout.index](#) | POST | 商家退出登陆 | true |
| [goods.goods_list](#) | POST | 商家商品列表 | true |
---
## 商家登陆接口（POST）（已停用）
* URL：seller_login-index.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| seller_name | 用户名 | null |
| password | md5加密后的密码 | MD5在客户端进行 |
| client | 客户端类型 | windows |
---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| seller_name| 用户名 | null |
| store_name| 店铺名称 | null |
| key| 登录令牌 | null |
---
## 商家退出登陆接口（POST）（已停用）
* URL：seller_logout-index.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| seller_name | 用户名 | null |
| key | 当前登录令牌 | null |
| client | 客户端类型 | windows |
---
##### 返回数据
* 成功 {"code":200,"datas":"1"}
* 失败 {"code":500,"datas":{"error":"错误信息"}}

---
## 商家商品列表接口（POST）（已停用）
* URL：seller_goods-goods_list.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| key | 当前登录令牌 | null |
| keyword | 商品搜索关键字 | windows |
| search_type | 搜索类型 | 默认0 0-商品名称 1-商家货号 2-商品CommonID |
| goods_type | 商品类型 | 默认online online-在售商品 offline-仓库商品 lockup-禁售商品 |
---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| goods_list | null | goods_commonid 商品CommonID<br>goods_name 商品名称<br>goods_price 商品价格<br>goods_storage_sum 商品库存<br>goods_addtime 商品发布时间<br>goods_image 商品图片URL<br>goods_state 商品状态 0-仓库 1-在售 10-禁售<br>goods_lock 商品锁定 0-未锁 1-已锁 |
---