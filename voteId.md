# vote/{id}

## `POST` 投票

### Request

key | type | required | comment
---|---|---|---
options | array(id) | ✓ | 投票的选项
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
options | string | 选项
```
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
  }
```

## `DELETE` 删除投票

### Request

key | type | required | comment
---|---|---|---

### Authorization

+ Logined


### Response

key | type | comment
---|---|---