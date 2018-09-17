# group

## `POST` 创建群组

### Request

key | type | required | comment
---|---|---|---
name | string | ✓ | 群组名字
type | string | ✓ |群组类型("users","options")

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