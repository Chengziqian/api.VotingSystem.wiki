# vote/{id}

## `POST` 投票

### Request

key | type | required | comment
---|---|---|---
vote | object<options_id: count> | ✓ | 投票信息

### Authorization

+ Logined


### Response

key | type | comment
---|---|---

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
name | string | 投票名称
introduction | string | 简介
start_time | string | 投票开始时间
end_time | string | 投票截止时间
type | int | 类型(0:公开, 1: 私有)

```
  {
    id: 1,
    name: "vote",
    introduction: "iii",
    start_time: "2018-09-19 12:22:23",
    end_time: "2018-09-19 12:22:23"
    type: 1
  }
```

## `DELETE` 删除投票

### Request

key | type | required | comment
---|---|---|---
id | int | ✓ | id

### Authorization

+ Logined


### Response

key | type | comment
---|---|---