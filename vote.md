# /vote

## `POST` 发起投票

### Request

key | type | required | comment
---|---|---|---
name | string | ✓ | 投票名称
introduction | string |  | 简介
start_time | string | ✓ | 投票开始时间
end_time | string | ✓ | 投票截止时间
type | int | ✓ | 类型(0:公开, 1: 私有)
member | array<user_id> | (type===1) | 成员

### Authorization

+ Logined

### Response

key | type | comment
---|---|---
id | int | 投票活动id
``` 
{
    id: 1
}
```

## `GET` 获取投票信息

### Request

key | type | required | comment
---|---|---|---

### Authorization

+ Logined


### Response

key | type | comment
---|---|---|---
name | string | 投票名称
introduction | string | 简介
start_time | string | 投票开始时间
end_time | string | 投票截止时间
type | int | 类型(0:公开, 1: 私有)
