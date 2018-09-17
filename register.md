# /auth/register

## `POST` 注册

### Request

key | type | required |comment
---|---|---|---|---|---
password | string | ✓ | 密码（sha1加密后）
username | string | ✓ | 用户名


### Response

key | type | comment
---|---|---|---
token | string | 用户的 Api-Token

```
{
  "token": "cc5b48fe-05a5-4350-8e02-dc8b328d613a"
}
```
