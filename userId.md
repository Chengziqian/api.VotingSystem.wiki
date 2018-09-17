# /user/{id}

## `GET` 获取当前登录用户信息

### Request

key | type | required | comment
---|---|---|---

### Authorization

+ Logined
+ Admin

### Response

key | type | comment
---|---|---
id | int | 用户id
access | int | 用户权限(0:普通用户，1:超级管理员)
username | string | 用户名


```
{
  "id": 1,
  "username": "root",
  "access": 0
}
```