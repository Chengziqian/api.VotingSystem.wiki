# group

## `POST` 创建群组

### Request

key | type | required | comment
---|---|---|---
name | string | ✓ | 群组名字
type | string | ✓ |群组类型("users","options")
content | array<user_id|option_name> | ✓ | 群组内容

### Authorization

+ Logined


### Response

key | type | comment
---|---|---
id | int | id

```
{
  id: 1
}
```