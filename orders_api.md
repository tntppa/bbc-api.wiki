# 会员相关接口列表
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
| [member_address.address_list](#) | POST | 地址列表 |
| [member_address.address_info](#) | POST | 地址详细信息 |
| [member_address.address_del](#) | POST | 地址删除 |
| [member_address.address_add](#) | POST | 地址添加 |
| [member_address.address_edit](#) | POST | 地址编辑 |
| [member_address.area_list](#) | POST | 地区列表 |

---
## 会员登陆接口（POST）
* URL：login.html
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