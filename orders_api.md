# 订单相关接口列表
---
| API列表 | 类型 | 描述 | mobileapi |
|:-------------:|:-------------|:-------------|:-------------|
| [member_order.order_list](#) | POST | 订单列表 | true |
| [member_order.order_cancel](#) | POST | 订单取消 | true |
| [member_order.order_receive](#) | POST | 订单确认发货 | true |
| [member_order.search_deliver](#) | POST | 订单物流信息 | true |
| [member_cart.cart_list](#) | POST | 购物车列表 | true |
| [member_cart.cart_add](#) | POST | 购物车添加 | true |
| [member_cart.cart_del](#) | POST | 购物车删除 | true |
| [member_cart.cart_edit_quantity](#) | POST | 购物车修改数量 | true |
| [member_invoice.invoice_list](#) | POST | 发票列表 | true |
| [member_invoice.invoice_add](#) | POST | 发票添加 | true |
| [member_invoice.invoice_del](#) | POST | 发票删除 | true |
| [member_invoice.invoice_content_list](#) | POST | 发票内容列表 | true |
| [member_buy.buy_step1](#) | POST | 购买第一步 | true |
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
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| [order_group_list](#) | 订单列表数据 | null |
|order_list | 订单列表 | order_id 订单id<br>order_sn 订单sn<br>store_name 店铺名称<br>goods_amount 商品总价<br>order_amount 订单总价<br>pd_amount 预存款支付总价<br>shipping_fee 运费<br>state_desc 状态文字<br>payment_name 支付方式文字<br>if_cancel 是否显示取消按钮 true/false<br>if_receive 是否显示确认收货按钮 true/false<br>if_lock 是否显示锁定中状态 true/false<br>if_deliver 是否显示查看物流按钮 true/false<br>extend_order_goods 订单商品列表<br>goods_name 商品名称<br>└goods_price 商品价格<br>└goods_num 商品购买数量<br>└goods_image_url 商品图片地址 |
|└pay_amount | 支付总额 | 该字段存在且大于0时显示支付按钮 |
|└add_time | 订单提交时间| null |
|└pay_sn | 支付编号 | null |
---
##### 订单状态附录
| 名称 | 状态 |
|:-------------:|:-------------|
| 0 | 已取消 |
| 10 | 未支付 |
| 20 | 已支付 |
| 30 | 已发货 |
| 40 | 交易成功 |
---
## 订单取消（未付款）接口（POST）
* URL：member_order-order_cancel.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| key | 当前登录令牌 | null |
| order_id | 订单编号 | null |
---
##### 返回数据
* 成功 {"code":200,"datas":"1"}

---
## 订单确认收货接口（POST）
* URL：member_order-order_receive.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| key | 当前登录令牌 | null |
| order_id | 订单编号 | null |
---
##### 返回数据
* 成功 {"code":200,"datas":"1"}

---
## 订单物流信息接口（POST）
* URL：member_order-search_deliver.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| key | 当前登录令牌 | null |
| order_id | 订单编号 | null |
---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| express_name | 物流公司名称 | null |
| shipping_code | 物流编号 | null |
| deliver_info | 物流信息 | null |
---
## 购物车列表接口（POST）
* URL：member_cart-cart_list.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| key | 当前登录令牌 | null |
---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| cart_list | 购物车信息列表 | cart_id 购物车编号<br>buyer_id 买家member_id<br>store_id 店铺编号<br>store_name 店铺名称<br>goods_id 商品编号<br>goods_name 商品名称<br>goods_price 商品价格<br>goods_num 购买数量<br>goods_image_url 图片地址<br>goods_sum 商品总价 |
| sum | 购物车总价 | null |
---
## 购物车添加接口（POST）
* URL：member_cart-cart_add.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| key | 当前登录令牌 | null |
| goods_id | 商品编号 | null |
| quantity | 购买数量 | null |
---
##### 返回数据
* 成功 {"code":200,"datas":"1"}
---
## 购物车删除接口（POST）
* URL：member_cart-cart_del.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| key | 当前登录令牌 | null |
| cat_id | 购物车编号 | null |
---
##### 返回数据
* 成功 {"code":200,"datas":"1"}

---

## 购物车添加接口（POST）
* URL：member_cart-cart_edit_quantity.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| key | 当前登录令牌 | null |
| cat_id | 购物车编号 | null |
| quantity | 新的购买数量 | null |
---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| quantity | 购买数量 | null |
| goods_price | 商品价格 | null |
| total_price | 商品总价 | null |
---
## 发票列表接口（POST）
* URL：member_invoice-invoice_list.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| key | 当前登录令牌 | null |
---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| invoice_list | null | null |
| --inv_id | 发票编号 | null |
| --inv_title | 发票抬头 | null |
| --inv_content | 发票内容 | null |
---
## 发票添加接口（POST）
* URL：member_invoice-invoice_add.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| key | 当前登录令牌 | null |
| inv_title_select | 发票类型，可选值：person(个人) company(单位) | null |
| inv_title | 发票抬头(inv_title_select为company时需要提交) | null |
| inv_content | 发票抬头(inv_title_select为company时需要提交) | null |
---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| inv_id | 发票编号 | null |
---
## 发票删除接口（POST）
* URL：member_invoice-invoice_del.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| key | 当前登录令牌 | null |
| inv_id | 发票编号 | null |
---
##### 返回数据
'1'
---
## 发票内容列表接口（POST）
* URL：member_invoice-invoice_content_list.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| key | 当前登录令牌 | null |
| inv_id | 发票编号 | null |
---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| invoice_content_list | 发票信息列表 | null |
---
## 购买第一步接口（POST）
* URL：member_buy-buy_step1.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| key | 当前登录令牌 | null |
| cart_id | 购物参数 | null |
| ifcart | 购物车购买标准 | null |
<h5>
注：cart_id说明<br>
立即购买： 第一个数字为商品编号，第二个数字为购买数量，用竖线分割。例：232`|`1 <br> 
购物车购买：第一个数字为购物车编号，第二个数字为购买数量，用竖线分割。多组用半角逗号<br>
分割，例：232`|`1,110`|`2 232商品购买1个，110商品购买2个<br>
</h5>

---

##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| ifcart | 购物车购买标志 | null |
| store_cart_list | 购物车列表 | 店铺编号为下标的数组 |
| --goods_list | 商品列表 | null |
| ----goods_num | 购买数量 | null |
| ----goods_id | 商品编号 | null |
| ----goods_commonid | 商品通用编号 | null |
| ----store_id | 店铺编号 | null |
| ----goods_name | 商品名称 | null |
| ----goods_price | 商品价格 | null |
| ----goods_image_url | 商品图片 | null |
| ----transport_id | 运费模板编号 | null |
| ----goods_freight | 运费 | null |
| ----goods_storage | 库存 | null |
| ----state | 商品是否有效 | true/false |
| ----storage_state | 发票信息列表 | null |
| ----cart_id | 购物车编号 | null |
| ----bl_id | 组合销售编号 | null |
| ----promotions_id | null | null |
| ----ifxianshi | null | null |
| ----premiums | 赠品标志 | null |
| ----goods_total | 总价 | null |
| --store_goods_total | 店铺商品总价 | 店铺编号为下标的数组 |
| --store_mansong_rule_list | 满送规则列表 | 店铺编号为下标的数组 |
| --store_vouche_list | 店铺代金券列表 | 数组下标是voucher_t_id |
| --freight | 是否免运费 |  0-免运费 1-需要计算运费 |
| --freight_message | 免运费时的说明 | null |
| --store_name | 店铺名称 | null |
| freight_hash | 运费hash | 选择地区时作为参数提交 |
| address_info | 收货地址信息 | null |
| ifshow_offpay | 支持货到付款时为true | null |
| vat_hash | 发票信息hash | null |
| inv_info | 发票信息 | null |
| available_predeposit | 可用预存款 | null |
| rpt_list | 平台红包列表 | 返回所有可用平台红包，地区变化后运费会变化，订单总价会变化，红包会有变化 |
| --rpacket_price | 红包面额 | null |
| --rpacket_limit | 满足这个值后才可以使用红包 | 当为0时表示使用无限制 |
| --rpacket_t_id | 红包ID | null |
| --desc | 红包描述 | 例：300元红包 有效期至 2015-06-09 消费满20000.00可用 |
| zk_list |  会员享受折扣描述 数组格式，下标为店铺ID，值为折扣内容描述 | null |

<h5>

注：rpt_list 红包展示说明<br>
值用竖线分割，第一个数字为红包ID，第二个数字为红包面额。例：3`|`100
网页端展示示例`:`<br>
`<select id="rpt" name="rpt">`<br>
  `<option value="竖线0.00">选择平台红包</option>`<br>
 `<option value="5竖线300">300元红包 有效期至 2015-06-09 消费满20000.00可用</option>`<br>
`</select>`<br>

</h5>

---