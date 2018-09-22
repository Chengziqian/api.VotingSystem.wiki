# group/{id}

## `GET` 获取投票信息

### Request

key | type | required | comment
---|---|---|---

### Authorization

+ Logined


### Response

key | type | comment
---|---|---
id | int | id
name | string | 群组名称
type | string | 群组类型
content | string(user_id/option_name) | 群组内容
```
  {
    id: 1,
    name: "vote",
    type: "users",
    content: [
        {
          id: 1
        },
        {
          id: 2
        },
        {
          id: 3
        }
    ]
  }
```