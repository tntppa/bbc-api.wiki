# 虚拟订单相关接口列表
---
| API列表 | 类型 | 描述 | mobileapi |
|:-------------|:-------------|:-------------|:-----------------|
| [member_vr_buy.buy_step1](#) | POST | 虚拟购买第一步 | true |
| [member_vr_buy.buy_step2](#) | POST | 虚拟购买第二步 | true |
| [member_vr_buy.buy_step3](#) | POST | 虚拟购买第三步 | true |
| [member_vr_order.order_list](#) | POST | 虚拟订单列表 | true |
| [member_vr_order.indate_code_list](#) | POST | 虚拟订单可用码列表 | true |
| [member_vr_order.order_cancel](#) | POST | 虚拟订单取消 | true |
| [member_payment.vr_pay](#) | POST | 虚拟订单支付 | true |
| [member_payment.wx_app_vr_pay](#) | POST | 获取虚拟订单微信APP支付信息 | true |


---
## 虚拟购买（POST）

### 虚拟购买第一步
* URL：member_vr_buy-buy_step1.html

##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| key | 当前登录令牌 | null |
| cart_id | 商品编号 | null |
| quantity | 购买数量 | null |

---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| goods_info | 商品信息 | null |
| store_info | 店铺信息 | null |

---
### 虚拟购买第二步
设置接收手机号
* URL：member_vr_buy-buy_step2.html

##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| key | 当前登录令牌 | null |
| goods_id | 商品编号 | null |
| quantity | 购买数量 | null |

---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| goods_info | 商品信息 | null |
| store_info | 店铺信息 | null |
| $member_info | 会员信息 | null |

---
### 虚拟购买第三步
生成订单
* URL：member_vr_buy-buy_step3.html

##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| key | 当前登录令牌 | null |
| goods_id | 商品编号 | null |
| quantity | 购买数量 | null |
| buyer_phone | 接收手机 | null |
| pd_pay | 是否使用预存款 | 1-是 0-否 |
| password | 支付密码(可以提前使用“验证支付密码”接口进行验证) | null |

---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| goods_info | 商品信息 | null |
| store_info | 店铺信息 | null |
| $member_info | 会员信息 | null |

---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| order_id | 订单编号 | null |

---
### 虚拟订单列表
* URL：member_vr_order-order_list.html

##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| key | 当前登录令牌 | null |

---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| order_list | 订单列表 | null |

---
### 虚拟订单可用码列表
* URL：member_vr_order-indate_code_list.html

##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| key | 当前登录令牌 | null |
| order_id | 订单编号 | null |

---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| code_list | 支付码列表 | null |
| --vr_code | 支付码 | null |
| --vr_indate | 使用期限 | null |

---
### 虚拟订单取消
* URL：member_vr_order-order_cancel.html

##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| key | 当前登录令牌 | null |
| order_id | 订单编号 | null |

---
##### 返回数据
'1'

---
### 虚拟订单支付
* URL：member_payment-vr_pay.html

##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| key | 当前登录令牌 | null |
| pay_sn | 支付编号(虚拟订单order_sn) | null |

---
### 获取虚拟订单微信APP支付信息
* URL：member_payment-wx_app_vr_pay.html

##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| key | 当前登录令牌 | null |
| pay_sn | 支付编号(虚拟订单order_sn) | null |

---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| appid | 微信开放平台appid | null |
| noncestr | 随机字符串 | null |
| package | 支付内容 | null |
| partnerid | 财付通id | null |
| prepayid | 微信预支付编号 | null |
| sign | 签名 | null |
| timestamp | 时间戳 | null |
