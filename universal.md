## 统一HTTP接口说明


### 1.1 统一发送接口
#### 1.1.1 接口地址：
http://ip:port/universal/send/v3
#### 1.1.2 请求示例：
POST 请求   JSON格式
```
--短信验证码发送
{
    "spid":"XXX",
    "pwd":"XXX",
    "timestamp":"1658199144",
    "mtype":"SMS",
    "tcode":"sms102365",
    "exmts":[
        {
            "tpram":{"verifycode","181625"},
            "receiver":"5283265xxxx",
            "sid":"CUS_ID_V3100001"
        }
    ]
}

--邮件模板发送
{
    "spid":"XXX",
    "pwd":"XXX",
    "timestamp":"1658199144",
    "mtype":"MAIL",
    "tcode":"mail102365",
    "exmts":[
        {
            "tpram":{"name":"zhangsan","age":"19"},
            "receiver":"1312887****@163.com",
            "sid":"CUS_ID_V3100001"
        },
        {
            "tpram":{"name":"lisi","age":"18"},
            "receiver":"1312889****@163.com",
            "sid":"CUS_ID_V3100002"
        }
    ]
}

--WABA模板发送
{
    "spid":"XXX",
    "pwd":"XXX",
    "timestamp":"1658199144",
    "mtype":"WABA",
    "tcode":"terangutility1",
    "exmts":[
        {
            "tpram":{
                "name":"code",
                "age":"12"
            },
            "receiver":"0085244808381",
            "sid":"CUS_ID_V3100001"
        }
    ]
}

```


#### 1.1.3 请求参数：

| 名称|类 型| 必填|说明 |
| -| ---- |--- |----- |
| spid|String	|是	|发送账号|
|pwd	|String	|是	|密码，见特别说明1|
|timestamp	|String	|是|	时间戳|
|mtype	|String	|是	|消息类型 SMS：短信 MAIL：邮件 VOICE：语音 WABA:whatsapp
|tcode	|String	|否	|模板编码，如果模板编码不为空则按模板进行发送
|message|String |否	|【相同】短信&邮件&语音内容发送（UTF-8编码后转16进制）例如：Hello world，经过编码后变成48656C6C6F20776F726C64 如果模板编码为空则必填|
|senderid|String|否|	指定senderid发送，用于短信消息渠道|
|sid|String|否|	自定义流水号（1-24位数字+字母）|
|receiver|String|否|	接收对象：字符串，多个接收对象使用英文逗号分隔，可以是手机号、邮件等。<br>多个接收对象使用英文逗号分隔|
|exmts|String|否|	扩展动态参数【存在此参数说明是每个终端接收到不一样的内容】|

exmts结构
| 名称|类 型| 必填|说明 |
| -| ---- |--- |----- |
|message|String|否|	【不同】短信&邮件&语音内容（UTF-8编码后转16进制）例如：Hello world，经过编码后变成48656C6C6F20776F726C64|
|receiver|String|否|	单个接收对象：字符串，是手机号、邮件等。|
|tpram|String|否|	Map<String,String>结构 key为模板参数名称，value为参数值  {"name":"xxx","age":"18"}|
|sid|String|否|	自定义流水号（1-24位数字+字母）|

特别说明1：
密文传输加密规则：
pwd = MD5(spid + 固定字符串(00000000) + pwd(明文) + timestamp), timestamp请传当前发送时间，否则可能超过有效期，校验不通过。
#### 1.1.4 返回字段：

|名称	|类型	|说明|
| ------- | ------- |------- |
|spid|	String	|发送账号|
|status	|String	|提交状态（参考提交状态错误码对照表）|
|desc|String	|状态描述|
|sid|String	|自定义流水号|
|results|String	|返回流水号和号码对照集合|

results结构
|名称	|类型	|说明|
| ------- | ------- |------- |
|receiver|	String	|邮箱号码&手机号码|
|msgid|String	|流水号|


#### 1.1.5 返回示例：
```
{
    "results": [
        {
            "msgid": "5180132024926408402",
            "receiver": "123@mail.com"
        },
        {
            "msgid": "5180132024926408403",
            "receiver": "123@mail.com"
        }
    ],
    "sid": "123",
    "spid": "XXX",
    "desc": "发送成功",
    "status": "0"
}

```
