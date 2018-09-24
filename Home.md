Welcome to the api.VotingSystem wiki!

## Rules

+ 遵循 `RESTful` API
+ 无状态设计，禁用 session，启用 token
+ 用户验证信息通过 HTTP Header `Api-Token` 或者 Parameter `token`（两者都存在时，parameter优先）
+ request 和 response 均采用 `application/json`
+ `PUT` 修改操作均可修改部分，即修改request中的非空value对应的key（与`PATCH`等同）
+ 无需 `/api` 前缀
+ HTTP方法
  + `GET` 获取
  + `POST` 增添
  + `PUT` 完整修改
  + `DELETE` 删除
+ HTTP返回代码如下
  + `200` 请求成功统一返回`200`，不单独区分`201`, `202`等
  + `400` 未知错误统一返回`400`
  + `401` 未登录
  + `403` 已登陆，权限不够
  + `404` 找不到
  + `422` 输入验证不通过
  + `500` 服务器内部错误
  + `503` 服务器维护中
+ 错误示例

```
{
  "message": "customer tip messages"
}
```

+ `422`错误示例

```
{
  "username": [
    "The username format is invalid."
  ]
}
```

### 用户
+ `GET` [auth](auth) 获取已登陆用户信息
+ `POST` [auth/login](login) 用户登录
+ `POST` [auth/register](register) 注册
+ `PUT` [user/changePwd](changePwd) 修改密码
+ `GET` [user/{id}](userId) 获取用户信息
+ `GET` [user](user) 搜索用户
### 投票
+ `POST`|`GET` [vote](vote) 发起投票|获取当前用户发起的所有投票的信息
+ `POST`|`GET`|`DELETE` [vote/{id}](voteId) 投票|获取某次投票信息|删除某次投票
+ `GET` [vote/{id}/result](result) 获取投票结果
+ `GET` [vote/{id}/isVoted](isVoted) 获取投票结果
### 预设群组

+ `POST`|`GET` [group](group) 创建预设群组|获取当前用户已创建的预设群组
+ `GET` [group/{id}](groupId) 获取某个群组的详细信息