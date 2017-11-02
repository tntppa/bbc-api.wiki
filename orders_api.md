# 订单相关接口列表
---
| API列表 | 类型 | 描述 |
|:-------------:|:-------------|:-------------|
| [login](#) | POST | 会员登录 |
| [login.register](#) | POST | 会员注册 |
| [member_feedback.feedback_add](#) | POST | 意见反馈 |
| [brand.recommend_list](#) | GET | 推荐品牌列表 |
| [logout](#) | POST | 会员退出登录 |
| [member.index](#) | POST | 会员信息 |
| [member_favorites.favorites_list](#) | POST | 收藏列表 |
| [member_favorites.favorites_add](#) | POST | 收藏添加 |
| [member_favorites.favorites_del](#) | POST | 收藏删除 |

---
## 订单列表接口（POST）
* URL：member_order-order_list.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| key | 当前登录令牌 | null |
---
##### 返回数据
* order_group_list
** order_list 订单列表
order_id 订单id
order_sn 订单sn
store_name 店铺名称
goods_amount 商品总价
order_amount 订单总价
pd_amount 预存款支付总价
shipping_fee 运费
state_desc 状态文字
payment_name 支付方式文字
if_cancel 是否显示取消按钮 true/false
if_receive 是否显示确认收货按钮 true/false
if_lock 是否显示锁定中状态 true/false
if_deliver 是否显示查看物流按钮 true/false
extend_order_goods 订单商品列表
goods_name 商品名称
goods_price 商品价格
goods_num 商品购买数量
goods_image_url 商品图片地址
pay_amount 支付总额，该字段存在且大于0时显示支付按钮
add_time 订单提交时间
pay_sn 支付编号

---