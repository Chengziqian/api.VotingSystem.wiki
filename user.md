# user

## `GET` 搜索用户

### Request

key | type | required | comment
---|---|---|---
username(模糊查询) | string | ✓ | 用户名


### Authorization


### Response
key | type | comment
---|---|---|---
id | string | 用户的id
username | string | 用户名

```
{
  id: 1,
  username: "root"
}
```
