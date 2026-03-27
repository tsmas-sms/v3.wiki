## RCS接口说明


### 1.1 RCS发送
#### 1.1.1 接口地址：
http://ip:port/rcs/send/v3
#### 1.1.2 请求示例：
POST 请求   JSON格式
```
{
	"spid": "XXX",
	"pwd": "XXX",
	"phones": "0062862565898,0062862565866",
	"sid": "123",
	"timestamp": "1658199144",
	"senderid": "1069111",
    "fback":"rcs回落短信成功。",
	"cardheader": {
		"title": "hello",
		"description": "",
        "imageurl":"https://sss.com/1.jpg",
        "urlThumbnail": "",
        "link"：{
              "text": "Pidela aqui",
              "texturl": "https://wellxb.com/ig022"
             }
        "horizontal": false，
        "bigImages": false
        }
    "cardbody": {
        "cards": [
            {
                "title": "Carousel Test 1",
                "description": "This a carousel",
                "urlImage": "https://rcs.com.mx/upload/260319101-banner1.png",
                "urlThumbnail": "",
                "call": {
                    "text": "Test",
                    "number": "+625549087116"
                }
            },
            {
                "title": "Carousel  Test 2",
                "description": "This is a carousel2",
                "urlImage": "https://rcs.com.mx/upload/2603191-banner2.png",
                "urlThumbnail": "",
                "link": {
                    "text": "Test",
                    "url": ""
                }
            }
        ]
    }
 }


```


#### 1.1.3 请求参数：

| 名称|类 型| 必填|说明 |
| -| ---- |--- |----- |
| spid|String	|是	|发送账号|
|pwd	|String	|是	|密码，见特别说明1|
|phones|String|	是|	接收号码,最大1000条,英文逗号分割|
|senderid|String	|是	|senderid|
|cardheader|JSON	|是	|cardheader消息内容，示例： 
     "title": "hello",
	 "description": "",
     "urlImage":"https://sss.com/1.jpg",
     "urlThumbnail": "",
     "link": {
           "text": "Click me",
           "url": "https://wellxb.com/ig022"
           }          
     "horizontal": false,
     "bigImages": false|
|timestamp	|String	|是|	时间戳|
|cardbody|JOSN|	是	|"cardbody": 
        "cards": [
            {
                "title": "Carousel Test 1",
                "description": "This a carousel",
                "urlImage": "https://rcs.com.mx/uploads/260319101-banner1.png",
                "urlThumbnail": "",
                "call": {
                    "text": "Test",
                    "number": "+625549087116"
                }
            },
            {
                "title": "Carousel  Test 2",
                "description": "This is a carousel2",
                "urlImage": "https://rcs.com.mx/uploads/260319101-banner1.png",
                "urlThumbnail": "",
                "link": {
                    "text": "Test",
                    "url": ""
                }
            }
        ]
|
|fback|String	|是|	RCS消息不支持，回落成短信的内容|
|sid|String	|是|	自定义流水号（1-24位数字+字母）|

cardheader
| 名称|类 型| 必填|说明 |
| -| ---- |--- |----- |
| spid|String	|是	|发送账号|
|pwd	|String	|是	|密码，见特别说明1|
|phones|String|	是|	接收号码,最大1000条,英文逗号分割|
|senderid|String	|是	|senderid


特别说明1：
密文传输加密规则：
pwd = MD5(spid + 固定字符串(00000000) + pwd(明文) + timestamp), timestamp请传当前发送时间，否则可能超过有效期，校验不通过。
#### 1.1.4 返回字段：

|名称	|类型	|说明|
| ------- | ------- |------- |
|spid|	String	|发送账号|
|status	|String	|提交状态（参考提交状态错误码对照表）|
|tcode	|String	|模板编码|

#### 1.1.5 返回示例：
```
{
    "spid": "XXX",
    "tcode": "code10000152",
    "status": "0"
}
```
