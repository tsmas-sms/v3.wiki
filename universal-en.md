## Unified HTTP interface description


### 1.1 Unified sending interface
#### 1.1.1 Interface address:
http://ip:port/universal/send/v3
#### 1.1.2 Request example:
POST request JSON format
```
--Send SMS verification code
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

--Send email template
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
--Send WABA template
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


#### 1.1.3 Request parameters:

| Name| Type| Required| Description|
| -| ---- |--- |----- |
| spid|String 	|Yes|Sending account|
|pwd 	|String|Yes|Password, see Special Note 1|
|timestamp 	|String|Yes|Timestamp|
|mtype 	|String|Yes|Message type SMS: SMS MAIL: Email VOICE: Voice WABA:whatsapp
|tcode 	|String|No|Template code. If the template code is not empty, send according to the template.
|message|String |No 	|[Same] SMS & email & voice content sent (UTF-8 encoded and converted to hexadecimal) For example: Hello world, after encoding, it becomes 48656C6C6F20776F726C64. Required if the template code is empty|
|senderid|String|No| 	Specify senderid to send, used for SMS message channel|
|sid|String|No| 	Custom serial number (1-24 digits + letters)|
|receiver|String|No| 	Receiver: string. Multiple receivers are separated by commas. They can be mobile phone numbers, email addresses, etc. <br>Multiple receivers are separated by commas|
|exmts|String|No| 	Extended dynamic parameter [The existence of this parameter means that each terminal receives different content]|

exmts structure
| Name| Type| Required| Description|
| -| ---- |--- |----- |
|message|String|No| 	[Different] SMS, email, and voice content (UTF-8 encoded and converted to hexadecimal) For example: Hello world, after encoding, it becomes 48656C6C6F20776F726C64|
|receiver|String|No| 	Single receiving object: string, such as mobile phone number, email, etc. |
|tpram|String|No| 	Map<String,String> structure key is the template parameter name, value is the parameter value {"name":"xxx","age":"18"}|
|sid|String|No| 	Custom serial number (1-24 digits + letters)|

Special Note 1:
Ciphertext transmission encryption rules:
pwd = MD5(spid + fixed string (00000000) + pwd(plain text) + timestamp), please enter the current sending time for timestamp, otherwise it may exceed the validity period and the verification will fail.
#### 1.1.4 Return fields:

|Name 	|Type|Description|
| ------- | ------- |------- |
|spid| 	String|Sending account|
|status 	|String|Submission status (refer to the submission status error code comparison table)|
|desc|String 	|Status description|
|sid|String 	|Custom serial number|
|results|String 	|Returns the serial number and number comparison set|

Results structure
|Name 	|Type|Description|
| ------- | ------- |------- |
|receiver| 	String|Email address & mobile phone number|
|msgid|String 	|Serial number|


#### 1.1.5 Return example:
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
"desc": "Sent successfully",
"status": "0"
}

```
