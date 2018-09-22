# /vote

## `POST` 发起投票

### Request

key | type | required | comment
---|---|---|---
name | string | ✓ | 投票名称
introduction | string |  | 简介
start_time | string | ✓ | 投票开始时间
end_time | string | ✓ | 投票截止时间
options | array<string> | ✓ | 选项
count | int | ✓ | 每人票数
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

## `GET` 获取当前用户发起的所有投票信息和公开投票信息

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
options | string | 选项
```
[
  {
    id: 1,
    name: "vote",
    introduction: "iii",
    start_time: "2018-09-19 12:22:23",
    end_time: "2018-09-19 12:22:23",
    options: [
        {
          id: 1,
          name: "OptionsA"
        },
        {
          id: 2,
          name: "OptionsB"
        },
        {
          id: 3,
          name: "OptionsC"
        }
    ]
  },
  {...},
  ...
]
```