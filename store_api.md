# 店铺相关接口列表
---
| API列表 | 类型 | 描述 | mobileapi |
|:-------------:|:-------------|:-------------|:-----------------|
| [store.store_info](#) | GET | 店铺详情 | true |
| [store.store_goods_class](#) | GET/POST | 店铺商品分类 | true |
| [store.store_goods](#) | GET | 店铺商品列表 | true |
| [member_favorites_store.favorites_list](#) | GET | 我的收藏店铺列表 | true |
| [member_favorites_store.favorites_add](#) | POST | 我的收藏店铺新增 | true |
| [member_favorites_store.favorites_del](#) | POST | 我的收藏店铺删除 | true |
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
| [store_info](#) | 店铺数据 | store_id 店铺ID<br>store_name 店铺名称<br>store_avatar 店铺头像<br>goods_count 商品数<br>store_collect 收藏数<br>is_favorate 如果传递登录令牌，则返回该店铺是否已被收藏<br>is_own_shop 是否自营店<br>store_credit_text 店铺动态评分<br>mb_title_img 页头背景图<br>mb_sliders 轮播多图<br>└img: 图片名称<br>└imgUrl: 图片地址<br>└type: 链接类型 （1: URL地址 2: 商品ID）<br>└link: 链接内容 URL地址或商品ID<br>rec_goods_list_count 推荐商品数<br>rec_goods_list 推荐商品 |
---
## 店铺商品分类接口（GET/POST）
* URL：store-store_goods_class.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| store_id | 店铺ID | null |
---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| [store_info](#) | 店铺信息 | store_id 店铺ID<br>store_name 店铺名称 |
| [store_goods_class](#) | 店铺商品分类 | id 分类ID<br>name 分类名称<br>level 分类层级，只有1和2级<br>pid 上级分类ID（若为1级则为0）<br> |
---
## 店铺商品列表接口（GET）
* URL：store-store_goods.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| store_id | 店铺ID | null |
| stc_id | 店铺商品分类ID | null |
| keyword | 关键词 | null |
| page | 每页显示数量 | null |
| key | 排序字段 | 1发布时间 2价格 3销量 4收藏数 |
| order | 排序顺序 | 1正序 2倒叙 |
| curpage | 当前页 | null |
---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| goods_id | 商品编号 | null |
| goods_name | 商品名称 | null |
| goods_price | 商品价格 | null |
| goods_marketprice | 商品市场价 | null |
| goods_salenum | 销量 | null |
| evaluation_good_star | 评价星级 | null |
| evaluation_count | 评价数 | null |
| sole_flag | 是否手机专享 | null |
| group_flag | 是否团购| null |
| xianshi_flag | 是否限时折扣 | null |
| goods_image |  图片名称 | null |
| goods_image_url |  图片地址 | null |
| is_fcode | 是否为F码商品 |  1-是 0-否 |
| is_appoint | 是否是预约商品 |  1-是 0-否 | 
| is_presell | 是否是预售商品 |  1-是 0-否 | 
| have_gift | 是否拥有赠品 |  1-是 0-否 | 
---
## 我的收藏店铺列表接口（GET）
* URL：member_favorites_store-favorites_list.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| key | 登录令牌 | null |

---
##### 返回数据
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| favorites_list | null | store_id 店铺ID<br>store_name 店铺名称<br>fav_time 收藏时间戳<br>fav_time_text 收藏时间<br>goods_count 商品数<br>store_collect 收藏数<br>store_avatar 店铺头像文件名<br>store_avatar_url 店铺头像文件URL |
---
## 我的收藏店铺新增接口（POST）
* URL：member_favorites_store-favorites_add.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| store_id | 店铺ID | null |
| key | 登录令牌 | null |
---
##### 返回数据
* 成功 {"code":200,"datas":"1"}
* 失败 {"code":500,"datas":{"error":"错误信息"}}

---
## 我的收藏店铺删除接口（POST）
* URL：member_favorites_store-favorites_del.html
##### 请求数据
---
| 名称 | 描述1| 描述2 |
|:-------------:|:-------------|:-------------|
| store_id | 店铺ID | null |
| key | 登录令牌 | null |
---
##### 返回数据
* 成功 {"code":200,"datas":"1"}
* 失败 {"code":500,"datas":{"error":"错误信息"}}

---