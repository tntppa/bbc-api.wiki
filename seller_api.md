# 商家相关接口列表
---
| API列表 | 类型 | 描述 | mobileapi |
|:-------------|:-------------|:-------------|:-------|
| [seller_login.index](#) | POST | 商家登陆 | true |
| [seller_logout.index](#) | POST | 商家退出登陆 | true |
| [goods.goods_list](#) | POST | 商家商品列表 | true |
| [seller_order.order_list](#) | POST | 商家订单列表 | true |
| [seller_goods_class.class_list](#) | POST | 商家可用商品列表 | true |
| [seller_goods_class.type_info](#) | POST | 商家规格属性 | true |
| [seller_store_goods_class.class_list](#) | POST | 商家店铺商品列表 | true |
| [seller_goods.goods_add](#) | POST | 商品发布列表 | true |
| [seller_album.image_upload](#) | POST | 商品图片上传 | true |
| [seller_goods.goods_info](#) | POST | 商品详细信息 | true |
| [seller_goods.goods_image_info](#) | POST | 商品图片详细信息 | true |
| [seller_goods.goods_edit](#) | POST | 商品编辑 | true |
| [seller_goods.edit_save_image](#) | POST | 商品图片编辑 | true |
| [seller_goods.goods_show](#) | POST | 商品上架 | true |
| [seller_goods.goods_unshow](#) | POST | 商品下架 | true |
| [seller_goods.goods_drop](#) | POST | 商品删除 | true |
| [seller_goods.order_cancel](#) | POST | 取消订单 | true |
| [seller_goods.order_ship_price](#) | POST | 修改运费 | true |
| [seller_express.get_list](#) | POST | 店铺默认物流公司 | true |
| [seller_express.get_zt_list](#) | POST | 自提服务站使用物流公司 | true |
| [seller_order.order_deliver_send](#) | POST | 商家发货 | true |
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
| cate_id | 商品分类编号 | null |
| cate_name | 商品分类名称 | null |
| g_name | 商品名称 | null |
| g_jingle | 商品卖点 | null |
| g_name | 提交的规格 | null |
| g_jingle | 规格名称 | null |
| spec | 规格值 | null |
| sp_name | 当前登录令牌 | null |
| sp_value | 当前登录令牌 | null |
| type_id | 类型编号 | null |
| attr | 商品属性 | null |
| g_price | 商品价格 | null |
| g_marketprice | 市场价 | null |
| g_costprice | 成本价 | null |
| g_discount | 折扣 | null |
| g_storage | 商品库存 | null |
| g_alarm | 库存预警值 | null |
| g_serial | 商家货号 | null |
| g_body | 商品描述 | null |
| m_body | 手机描述 | null |
| province_id | 所在地一级 | null |
| city_id | 所在地二级 | null |
| g_freight | 运费 | null |
| freight |  使用运费模板 | 0-不使用 1-使用 |
| transport_id | 运费模板编号 | null |
| transport_title | 运费模板标题 | null |
| g_vat | 是否增值税发票 | 0-否 1-是 |
| sgcate_id | 本店分类编号 | null |
| g_commend | 商品推荐 | 0-不推荐 1-推荐 |
| image_path | 商品主图文件名称 | null |
| image_all | 其它商品图文件名 | 用逗号分隔 |
| g_state | 商品状态 | 0-下架 1-正常 |
---
attr范例
attr[206][name]=材质 206为属性编号，“材质”为属性名称
attr[206][2050]=棉 206为属性编号，2050为属性所选值得编号，“棉”为属性所选值的文字
返回数据
<h5>
attr范例<br>
attr[206][name]=材质 206为属性编号，“材质”为属性名称<br>
attr[206][2050]=棉 206为属性编号，2050为属性所选值得编号，“棉”为属性所选值的文字<br>
</h5>
##### 返回数据
common_id 商品公共编号
---

## 商家图片上传接口（POST）
* URL：seller_goods-goods_add.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| key | 当前登录令牌 | null |
| cate_id | 商品分类编号 | null |
| cate_name | 商品分类名称 | null |
| g_name | 商品名称 | null |
| g_jingle | 商品卖点 | null |
| g_name | 提交的规格 | null |
| g_jingle | 规格名称 | null |
| spec | 规格值 | null |
| sp_name | 当前登录令牌 | null |
| sp_value | 当前登录令牌 | null |
| type_id | 类型编号 | null |
| attr | 商品属性 | null |
| g_price | 商品价格 | null |
| g_marketprice | 市场价 | null |
| g_costprice | 成本价 | null |
| g_discount | 折扣 | null |
| g_storage | 商品库存 | null |
| g_alarm | 库存预警值 | null |
| g_serial | 商家货号 | null |
| g_body | 商品描述 | null |
| m_body | 手机描述 | null |
| province_id | 所在地一级 | null |
| city_id | 所在地二级 | null |
| g_freight | 运费 | null |
| freight |  使用运费模板 | 0-不使用 1-使用 |
| transport_id | 运费模板编号 | null |
| transport_title | 运费模板标题 | null |
| g_vat | 是否增值税发票 | 0-否 1-是 |
| sgcate_id | 本店分类编号 | null |
| g_commend | 商品推荐 | 0-不推荐 1-推荐 |
| image_path | 商品主图文件名称 | null |
| image_all | 其它商品图文件名 | 用逗号分隔 |
| g_state | 商品状态 | 0-下架 1-正常 |
---
##### 返回数据
common_id 商品公共编号

---
## 商品图片上传（POST）
* seller_album-image_upload.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| key | 商家登录令牌 | null |
| name | FILES字段名 | null |
| FILES | 图片 | null |

---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| image_name | 商城图片名称 | null |


---
## 商品详细信息接口（POST）
* URL：seller_goods-goods_info.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| key | 商家登录令牌 | null |
| goods_commonid | 商品CommonID | null |

---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| goodscommon_info | null | null |
| --goods_commonid | 商品SPU | null |
| --goods_name | 商品名称 | null |
| --goods_jingle | 广告语 | null |
| --gc_id | 分类id | null |
| --gc_id_1 | 一级分类id | null |
| --gc_id_2 | 二级分类id | null |
| --gc_id_3 | 三级分类id | null |
| --gc_name | 分类名称 | null |
| --store_id | 店铺id | null |
| --store_name | 店铺名称 | null |
| --g_storage | 商品总库存 | null |
| --spec_name | 规格 | null |
| ---规格id | 规格名称 | null |
| --spec_value | 规格值（序列化） | null |
| --brand_id | 品牌id | null |
| --brand_name | 品牌名称 | null |
| --type_id | 类型id | null |
| --goods_image | 商品图 | null |
| --goods_image_url | 商品图链接 | null |
| --goods_attr | 商品属性（序列化） | null |
| --goods_custom | 自定义属性（序列化） | null |
| --goods_body | 商品描述 | null |
| --mobile_body | 手机端描述 | null |
| --goods_state | 商品状态 | null |
| --goods_stateremark | 下架原因 | null |
| --goods_verify | 商品审核状态 | null |
| --goods_verifyremark | 审核失败原因 | null |
| --goods_lock | 商品锁定状态 | null |
| --goods_addtime | 添加时间 | null |
| --goods_selltime | 自动上架时间 | null |
| --goods_price | 商品价格 | null |
| --goods_marketprice | 市场价 | null |
| --goods_costprice | 成本价 | null |
| --goods_discount | 折扣 | null |
| --goods_serial | 商家编号 | null |
| --goods_storage_alarm | 库存预警 | null |
| --goods_barcode | 商品条码 | null |
| --transport_id | 运费模板id | null |
| --transport_title | 运费模板标题 | null |
| --goods_commend | 商品推荐 | null |
| --goods_freight | 运费 | null |
| --goods_vat | 是否开具增值税发票 | null |
| --areaid_1 | 一级地区id | null |
| --areaid_2 | 二级地区id | null |
| --goods_stcids | 店铺分类id串 | null |
| --plateid_top | 顶部关联板式 | null |
| --plateid_bottom | 底部关联板式 | null |
| --is_virtual | 虚拟商品标示 | null |
| --virtual_indate | 有效期 | null |
| --virtual_limit | 购买上限 | null |
| --virtual_invalid_refund | 是否允许过去退款 | null |
| --is_appoit | 预约标示 | null |
| --appoint_satedate | 预约商品出售时间 | null |
| --sup_id | 供应商id | null |
| --is_own_shop | 自营商品标示 | null |
| sp_value | 商品规格数据 | null |
| --i_1\|marketprice | 市场价 | null |
| --i_1\|price | 价格 | null |
| --i_1\|id | 商品id（SKU） | null |
| --i_1\|stock | 库存 | null |
| --i_1\|alarm | 库存预警 | null |
| --i_1\|sku | 商家编号 | null |
| --i_1\|barcode | 商品条码 | null |
| --i_2\|marketprice | 市场价 | null |
| --i_2\|price | 价格 | null |
| --i_2\|id | 商品id（SKU） | null |
| --i_2\|stock | 库存 | null |
| --i_2\|alarm | 库存预警 | null |
| --i_2\|sku | 商家编号 | null |
| --i_2\|barcode | 商品条码 | null |
| attr_checked | 选中的属性id数组 | null |
| spec_checked | 选中的规格id和名称数组 | null |
| --id  | 规格id | null |
| --name | 规格名称 | null |
| spec_json | null | null |
| --sp_id | 规格id | null |
| ---sp_value_id | 规格值id | null |
| ----sp_value_name | 规格值名称 | null |
| ----sp_value_color | 规格值颜色 | null |
| spec_list | null | null |
| --sp_id | 规格id | null |
| ---sp_name | 规格名称 | null |
| ---value | 规格值数组 | null |
| ----sp_value_id | 规格值id | null |
| ----sp_value_name | 规格值名称 | null |
| ----sp_value_color | 规格值颜色 | null |
| attr_list | null | null |
| --attr_id | 属性id | null |
| ---attr_name | 属性名称 | null |
| ---value | 属性值数组 | null |
| ----attr_value_id | 属性值id | null |
| ----attr_value_name | 属性值名称 | null |
| image_list | 商品图片列表 | null |
| --color_id | 颜色id | null |
| ---goods_image_id | null | null |
| ---goods_commonid | null | null |
| ---store_id | null | null |
| ---color_id | null | null |
| ---goods_image | null | null |
| ---goods_image_sort | null | null |
| ---is_default | null | null |

---
## 商品图片详细信息（POST）
* URL：seller_goods-goods_image_info.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| key | 商家登录令牌 | null |
| goods_commonid | 商品CommonID（SPU） | null |

---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| image_list | 商品图片列表 | null |
| --color_id | 颜色id | null |
| --spec_name | 规格值名称 | null |
| --images | null | null |
| ---goods_image_id | null | null |
| ---goods_commonid | null | null |
| ---store_id | null | null |
| ---color_id | 颜色规格的规格值id | null |
| ---goods_image | 商品图 | null |
| ---goods_image_url | 商品图链接 | null |
| ---goods_image_sort | 排序 | null |
| ---is_default | 1为默认主题，每组color_id只有一个 | null |

---
## 商品编辑（POST）
* URL：seller_goods-goods_edit.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| key | 商家登录令牌 | null |
| commonid | 商品commonid（SPU） | null |
| cate_id | 商品分类编号 | null |
| cate_name | 商品分类名称,例：服饰鞋帽&gt;女装&gt;针织衫 | null |
| g_name | 商品名称 | null |
| g_jingle | 商品卖点 | null |
| spec | 提交的规格，参见下方范例 | null |
| sp_name | 规格名称，参见下方范例 | null |
| sp_value | 规格值，参见下方范例 | null |
| type_id | 类型编号 | null |
| attr | 商品属性，参见下方范例 | null |
| g_price | 商品价格 | null |
| g_marketprice | 市场价 | null |
| g_costprice | 成本价 | null |
| g_discount | 折扣 | null |
| g_storage | 商品库存 | null |
| g_alarm | 库存预警值 | null |
| g_serial | 商家货号 | null |
| g_barcode | 商品条形码 | null |
| g_body | 商品描述 | null |
| m_body | 手机描述 | null |
| province_id | 所在地一级 | null |
| city_id | 所在地二级 | null |
| g_freight | 运费 | null |
| freight | 使用运费模板 | 0-不使用 1-使用 |
| transport_id | 运费模板编号 | null |
| transport_title | 运费模板标题 | null |
| g_vat | 是否增值税发票 | 0-否 1-是 |
| sgcate_id | 本店分类编号 | null |
| g_commend | 商品推荐 | 0-不推荐 1-推荐 |
| image_path | 商品主图文件名称 | null |
| g_state | 商品状态 | 0-下架 1-正常 |

##### sp_name范例
所有规格，下标为规格编号，值为规格名称
* sp_name[1]=颜色
* sp_name[15]=尺寸

##### sp_value范例
所有规格值，一级下标为规格编号，二级下标为规格值编号，值为规格值名称
* sp_value[1][247]=黑色
* sp_value[15][434]=XL

##### spec范例
所有规格值组合，数组一级下标为"i_"加上规格组合编号
* spec[i_1][alarm] 预警值
* spec[i_1][barcode] 条码
* spec[i_1][marketprice] 市场价
* spec[i_1][price] 商品价格
* spec[i_1][sku] 商家货号
* spec[i_1][stock] 库存
* spec[i_1][color_id] 颜色编号，如果规格中有颜
* spec[i_1][goods_id] 商品id（SKU）
* spec[i_1][sp_value][247]=黑色 具体规格
* spec[i_1][sp_value][434]=XL 具体规格

##### attr范例

* attr[206][name]=材质 206为属性编号，“材质”为属性名称
* attr[206][2050]=棉 206为属性编号，2050为属性所选值得编号，“棉”为属性所选值的文字

---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| common_id | 商品公共编号 | null |

---
## 商品图片编辑（POST）
* URL：seller_goods-edit_save_image.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| key | 商家登录令牌 | null |
| commonid | 商品CommonID（SPU） | null |
| img | 商品图数组 | 规则请看img范例 |

##### img范例
> img[206][1][name]=1_04752627678636481.jpg  // 图片名称
>   img[206][1][sort]=0 // 排序
>   img[206][1][default]=1 // 默认主题
>   img[206][2][name]=1_04752627678636482.jpg
>   img[206][2][sort]=0   
>   img[206][2][default]=0 // 206 为颜色规格的规格值id

##### 操作成功
> //操作成返回"1"
> {"code":200,"datas":{"1"}}

##### 错误
> //出现错误返回error，error内为错误信息
> {"code":200,"datas":{"error":"参数错误"}}

---
## 商品上架（POST）
* URL：seller_goods-goods_show.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| key | 当前登录令牌 | null |
| commonids[] | 商品公共编号(SPU) | null |

##### 操作成功
> //操作成返回"1"
> {"code":200,"datas":{"1"}}

##### 错误
> //出现错误返回error，error内为错误信息
> {"code":200,"datas":{"error":"参数错误"}}

---
## 商品下架（POST）
* URL：seller_goods-goods_unshow.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| key | 当前登录令牌 | null |
| commonids[] | 商品公共编号(SPU) | null |

##### 操作成功
> //操作成返回"1"
> {"code":200,"datas":{"1"}}

##### 错误
> //出现错误返回error，error内为错误信息
> {"code":200,"datas":{"error":"参数错误"}}

---
## 商品删除（POST）
* URL：seller_goods-goods_drop.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| key | 当前登录令牌 | null |
| commonids[] | 商品公共编号(SPU) | null |

##### 操作成功
> //操作成返回"1"
> {"code":200,"datas":{"1"}}

##### 错误
> //出现错误返回error，error内为错误信息
> {"code":200,"datas":{"error":"参数错误"}}

---
## 取消订单（POST）
* URL：seller_goods-order_cancel.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| key | 当前登录令牌 | null |
| order_id | 订单ID | null |
| reason | 关闭原因 | null |

##### 操作成功
> //操作成返回"1"
> {"code":200,"datas":{"1"}}

##### 错误
> //出现错误返回error，error内为错误信息
> {"code":200,"datas":{"error":"参数错误"}}


---
## 修改运费（POST）
* URL：seller_goods-order_ship_price.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| key | 当前登录令牌 | null |
| order_id | 订单ID | null |
| shipping_fee | 修改后的运费金额 | null |

##### 操作成功
> //操作成返回"1"
> {"code":200,"datas":{"1"}}

##### 错误
> //出现错误返回error，error内为错误信息
> {"code":200,"datas":{"error":"参数错误"}}

---
## 店铺默认物流公司（POST）
* URL：seller_express-get_list.html

##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| key | 当前登录令牌 | null |

---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| express_array[] | null | null |
| --id | 索引ID | null |
| --e_name | 公司名称 | null |
| --e_state | 状态 | null |
| --e_code | 编号 | null |
| --e_letter | 首字母 | null |
| --e_order | 1常用2不常用 | null |
| --e_url | 公司网址 | null |
| --e_zt_state | 是否支持服务站配送 | 0否1是 |

---
## 自提服务站使用物流公司（POST）
* URL：seller_express-get_zt_list.html

##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| key | 当前登录令牌 | null |

---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| express_array[] | null | null |
| --id | 索引ID | null |
| --e_name | 公司名称 | null |
| --e_state | 状态 | null |
| --e_code | 编号 | null |
| --e_letter | 首字母 | null |
| --e_order | 1常用2不常用 | null |
| --e_url | 公司网址 | null |
| --e_zt_state | 是否支持服务站配送 | 0否1是 |


---
## 商家发货（POST）
* URL：seller_order-order_deliver_send.html

##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------|:-------------|:-------------|
| key | 当前登录令牌 | null |
| order_id | 订单ID | null |
| deliver_explain | 发货备注 | null |
| shipping_express_id | 配送公司ID | null |
| shipping_code | 物流单号 | null |

##### 操作成功
> //操作成返回"1"
> {"code":200,"datas":{"1"}}

##### 错误
> //出现错误返回error，error内为错误信息
> {"code":200,"datas":{"error":"参数错误"}}