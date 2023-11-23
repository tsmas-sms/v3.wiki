### 一、短信回填
> #### 1.1 接口地址：
          http://ip:port/sms/fallback/v3
> #### 1.2 请求示例：

POST 请求   JSON格式

```
{
    "spid":"XXX",
    "pwd":"XXX",
    "phone":"0062862565898",
    "msgid":"123",
    "timestamp":"1658199144"
}
```


> #### 1.3 请求参数：

| 名称  | 类型  | 必填  | 说明  |
|---|---|---|---|

|spid | String | 是 | 发送账号 |
|pwd | String | 是 | 密码 |
|timestamp | String | 是 | 时间戳 |
|msgid | String | 是 | 发送提交返回的流水 |
|phone | String | 否 | 号码（流水和号码必须填一个） |


特别说明1：
密文传输加密规则：
pwd = MD5(spid + 固定字符串(00000000) + pwd(明文) + timestamp), timestamp请传当前发送时间，否则可能超过有效期，校验不通过。
> #### 1.4 返回字段：

|名称|	类型|	说明|
|---|---|---|
|spid	|String|	发送账号|
|status	|String	|提交状态（参考提交状态错误码对照表）|

> #### 1.5 返回示例：

```
{
    "spid": "XXX",
    "status": "0"
}
   
```