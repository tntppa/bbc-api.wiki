# 店铺相关接口列表
---
| API列表 | 类型 | 描述 |
|:-------------:|:-------------|:-------------|
| [store.store_info](#) | POST | 订单列表 |
| [member_order.order_cancel](#) | POST | 订单取消 |
| [member_order.order_receive](#) | POST | 订单确认发货 |
| [member_order.search_deliver](#) | POST | 订单物流信息 |
| [member_cart.cart_list](#) | POST | 购物车列表 |
| [member_cart.cart_add](#) | POST | 购物车添加 |
| [member_cart.cart_del](#) | POST | 购物车删除 |
| [member_cart.cart_edit_quantity](#) | POST | 购物车修改数量 |
---
## 店铺详情接口（POST）
* URL：store-store_info.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| store_id | 店铺ID | null |
| key | 登录令牌 | 登陆后提交令牌返回是否已经收藏该店铺 |
---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| [store_info](#) | 店铺数据 | store_id 店铺ID<br>
store_name 店铺名称<br>
store_avatar 店铺头像<br>
goods_count 商品数<br>
store_collect 收藏数<br>
is_favorate 如果传递登录令牌，则返回该店铺是否已被收藏<br>
is_own_shop 是否自营店<br>
store_credit_text 店铺动态评分<br>
mb_title_img 页头背景图<br>
mb_sliders 轮播多图<br>
 └img: 图片名称<br>
 └imgUrl: 图片地址<br>
 └type: 链接类型 （1: URL地址 2: 商品ID）<br>
 └link: 链接内容 URL地址或商品ID<br>
rec_goods_list_count 推荐商品数<br>
rec_goods_list 推荐商品 |

---