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
{ 
     "title": "hello",
	 "description": "",
     "urlImage":"https://sss.com/1.jpg",
     "urlThumbnail": "",
     "link": {
           "text": "Click me",
           "url": "https://wellxb.com/ig022"
           }          
     "horizontal": false,
     "bigImages": false
}
|
|timestamp	|String	|是|	时间戳|
|cardbody|JOSN|	是	|"cardbody": {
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
    }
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

●base64编码转换示例代码（文件内容转base64编码）
```
package com;
import cn.hutool.core.codec.Base64;
import java.io.File;
import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.io.IOException;
public class Test {
    public static void main(String[] args) {
        File f = new File("c:\\tmp\\2.m4a");
        System.out.println(file2Base64(f));
    }
    public static String file2Base64(File file) {
        if(file==null) {
            return null;
        }
        String base64 = null;
        FileInputStream fin = null;
        try {
            fin = new FileInputStream(file);
            byte[] buff = new byte[fin.available()];
            fin.read(buff);
            base64 = Base64.encode(buff);
        } catch (FileNotFoundException e) {
            e.printStackTrace();
        } catch (IOException e) {
            e.printStackTrace();
        } finally {
            if (fin != null) {
                try {
                    fin.close();
                } catch (IOException e) {
                    e.printStackTrace();
                }
            }
        }
        return base64;
    }
}
```

### 1.2 语音模板查询

#### 1.2.1 接口地址：
http://ip:port/voice/template/state/v3
#### 1.2.2 请求示例：
POST 请求   JSON格式
```
{
    "spid":"XXX",
    "pwd":"XXX",
    "tcode":"code10000152",
    "timestamp":"1658199144"
}
```
#### 1.2.3 请求参数：
| 名称|类 型| 必填|说明 |
| -| ---- |--- |----- |
|spid	|String	|是	|发送账号
|pwd	|String|	是|	密码
|tcode	|String	|是	|模板编码
|timestamp|	String	|是|	时间戳

#### 1.2.4 返回字段：
|名称	|类型	|说明|
| ------- | ------- |------- |
|spid|	String|	发送账号
|status	|String|	提交状态（参考提交状态错误码对照表）
|desc	|String	|状态描述
|auditstatus|	String	|审核状态 1-审核通过 2-审核不通过 3-审核中 4-禁用
|tcode|	String|	模板编码
lang	|String|	语言代码

#### 1.2.5 返回示例：
```
{
    "spid": "XXX",
    "tcode": "code10000152",
    "auditstatus":"3",
    "lang": "en",
    "status": "0"
}
```

### 1.3 语音发起呼叫
#### 1.3.1 接口地址：
http://ip:port/voice/call/v3
#### 1.3.2 请求示例：
POST 请求   JSON格式
```
{
    "spid":"XXX",
    "pwd":"XXX",
    "extnumber":"0062862565866",
    "disnumber":"0062862565865",
    "phone":"0062862565866",
    "sid":"123",
    "timestamp":"1658199144"
}
```
#### 1.3.3 请求参数：
| 名称|类 型| 必填|说明 |
| -| ---- |--- |----- |
spid	|String	|是	|发送账号
pwd	|String	|是	|密码
extnumber|String	|是	|坐席号
disnumber|String	|是	|主叫
phone   |String	|是	|被叫
timestamp|	String	|是|	时间戳
sid	|String	|否	|自定义流水号（1-24位数字+字母）

#### 1.3.4 返回字段：
|名称	|类型	|说明|
| ------- | ------- |------- |
spid	|String	|发送账号
status	|String	|提交状态（参考提交状态错误码对照表）
desc	|String|	状态描述
sid	|String	|自定义流水号
phone|String	|客户号码



#### 1.3.5 返回示例：
```
{
    "phone": "0062862565866"
    "sid": "123",
    "spid": "XXX",
    "desc": "发送成功",
    "status": "0"
}
```
### 1.4 语音发起挂断
#### 1.4.1 接口地址：
http://ip:port/voice/hangup/v3
#### 1.4.2 请求示例：
POST 请求   JSON格式
```
{
    "spid":"XXX",
    "pwd":"XXX",
    "extnumber":"0062862565866",
    "phone":"006210000152",
    "timestamp":"1658199144"
}
```
#### 1.4.3 请求参数：
| 名称|类 型| 必填|说明 |
| -| ---- |--- |----- |
spid	|String	|是	|发送账号
pwd	|String	|是	|密码
extnumber|	String	|是	|坐席号
phone|String	|是	|客户号码
timestamp|	String	|是|	时间戳


#### 1.4.4 返回字段：
|名称	|类型	|说明|
| ------- | ------- |------- |
spid	|String	|发送账号
status	|String	|提交状态（参考提交状态错误码对照表）
desc	|String|	状态描述


#### 1.4.5 返回示例：
```
{
    "sid": "123",
    "spid": "XXX",
    "desc": "挂断成功",
    "status": "0"
}
```

### 1.5 语音通知模板发送
#### 1.5.1 接口地址：
http://ip:port/voice/sendnotice/v3
#### 1.5.2 请求示例：
POST 请求   JSON格式
```
{
    "spid":"XXX",
    "pwd":"XXX",
    "phones":"0062862565898,0062862565866",
    "tcode":"code10000152",
    "sid":"123",
    "timestamp":"1658199144"
}
```
#### 1.5.3 请求参数：
| 名称|类 型| 必填|说明 |
| -| ---- |--- |----- |
spid	|String	|是	|发送账号
pwd	|String	|是	|密码
phones|	String	|是	|短信接收号码,最大1000条,英文逗号分割
tcode	|String	|是	|模板编码
timestamp|	String	|是|	时间戳
sid	|String	|否	|自定义流水号（1-24位数字+字母）

#### 1.5.4 返回字段：
|名称	|类型	|说明|
| ------- | ------- |------- |
spid	|String	|发送账号
status	|String	|提交状态（参考提交状态错误码对照表）
desc	|String|	状态描述
sid	|String	|自定义流水号
results	|String	|返回流水号和号码对照集合

results

|名称	|类型	|说明|
| ------- | ------- |------- |
phone	|String	|手机号码
callid	|String	|流水号

#### 1.5.5 返回示例：
```
{
    "results": [
        {
            "callid": "5180132024926408402",
            "phone": "0062862565898"
        },
        {
            "callid": "5180132024926408403",
            "phone": "0062862565866"
        }
    ],
    "sid": "123",
    "spid": "XXX",
    "desc": "发送成功",
    "status": "0"
}
```
### 1.6 语音通知文件发送
#### 1.6.1 接口地址：
http://ip:port/voice/sendfile/v3
#### 1.6.2 请求示例：
POST 请求   JSON格式
```
{
    "spid":"XXX",
    "pwd":"XXX",
    "phone":"0062862565898",
    "url":"http://127.0.0.1:8888/abc.wav",
    "sid":"123",
    "timestamp":"1658199144"
}
```
#### 1.6.3 请求参数：
| 名称|类 型| 必填|说明 |
| -| ---- |--- |----- |
spid	|String	|是	|发送账号
pwd	|String	|是	|密码
phone   |String	|是	|客户号码
url|String	|是	|语音文件地址URL
timestamp|	String	|是|	时间戳
sid	|String	|否	|自定义流水号（1-24位数字+字母）

#### 1.6.4 返回字段：
|名称	|类型	|说明|
| ------- | ------- |------- |
spid	|String	|发送账号
status	|String	|提交状态（参考提交状态错误码对照表）
desc	|String|	状态描述
sid	|String	|自定义流水号
phone|String	|客户号码



#### 1.6.5 返回示例：
```
{
    "phone": "0062862565866"
    "sid": "123",
    "spid": "XXX",
    "desc": "发送成功",
    "status": "0"
}
```
### 1.7 语音验证码模板发送
#### 1.7.1 接口地址：
http://ip:port/voice/sendotp/v3
#### 1.7.2 请求示例：
POST 请求   JSON格式
```
{
    "spid":"XXX",
    "pwd":"XXX",
    "phone":"0062862565898",
    "tcode":"code10000152",
    "vcode":"123456",
    "sid":"123",
    "timestamp":"1658199144"
}
```
#### 1.7.3 请求参数：
| 名称|类 型| 必填|说明 |
| -| ---- |--- |----- |
spid	|String	|是	|发送账号
pwd	|String	|是	|密码
phone	|String|	是|	短信接收号码,单个号码
tcode	|String	|是	|模板编码（必须配合模板编码，且模板为TXT类型）
vcode	|String	|是	|4-8位数字，124564  
timestamp	|String|	是|	时间戳
sid	|String	|否	|自定义流水号（1-24位数字+字母）

#### 1.7.4 返回字段：
|名称	|类型	|说明|
| ------- | ------- |------- |
spid	|String|	发送账号
status	|String|	提交状态（参考提交状态错误码对照表）
desc	|String	|状态描述
sid	|String|	自定义流水号
results	|String	|返回流水号和号码对照集合

results

|名称	|类型	|说明|
| ------- | ------- |------- |
phone	|String	|手机号码
callid	|String	|流水号

#### 1.7.5 返回示例：
```
{
    "results": [
        {
            "callid": "5180132024926408402",
            "phone": "0062862565898"
        },
        {
            "callid": "5180132024926408403",
            "phone": "0062862565866"
        }
    ],
    "sid": "123",
    "spid": "XXX",
    "desc": "发送成功",
    "status": "0"
}
```
### 1.8 语音动参模板发送
#### 1.8.1 接口地址：
http://ip:port/voice/senddyn/v3
#### 1.8.2 请求示例：
POST 请求   JSON格式
```
{
    "spid":"XXX",
    "pwd":"XXX",
    "phone":"0062862565898",
    "tcode":"code10000152",
    "tpram":{"name":"yintong","age":"18"},
    "sid":"123",
    "timestamp":"1658199144"
}
```
#### 1.8.3 请求参数：
| 名称|类 型| 必填|说明 |
| -| ---- |--- |----- |
spid	|String	|是	|发送账号
pwd	|String	|是	|密码
phone	|String|	是|	短信接收号码,单个号码
tcode	|String	|是	|模板编码（必须配合模板编码，且模板为TXT类型）  
tpram	|map    |否	|变量  { “key1”：“value1“，“key2”：“value2“}}
timestamp	|String|	是|	时间戳
sid	|String	|否	|自定义流水号（1-24位数字+字母）

#### 1.8.4 返回字段：
|名称	|类型	|说明|
| ------- | ------- |------- |
spid	|String|	发送账号
status	|String|	提交状态（参考提交状态错误码对照表）
desc	|String	|状态描述
sid	|String|	自定义流水号
results	|String	|返回流水号和号码对照集合

results

|名称	|类型	|说明|
| ------- | ------- |------- |
phone	|String	|手机号码
callid  |String	|流水号

#### 1.8.5 返回示例：
```
{
    "results": [
        {
            "callid": "5180132024926408402",
            "phone": "0062862565898"
        },
        {
            "callid": "5180132024926408403",
            "phone": "0062862565866"
        }
    ],
    "sid": "123",
    "spid": "XXX",
    "desc": "发送成功",
    "status": "0"
}
```

### 1.9 回执地址配置
#### 1.9.1 接口地址：
http://ip:port/voice/callback/v3
#### 1.9.2 请求示例：
POST 请求   JSON格式
```
{
    "spid":"XXX",
    "pwd":"XXX",
    "voicecallback":"http://ip:port/voice/callback",
    "timestamp":"0901203005"
}
```
#### 1.9.3 请求参数：
| 名称|类 型| 必填|说明 |
| -| ---- |--- |----- |
spid	|String|	是|	发送账号
pwd	|String	|是	|密码
voicecallback	|String	|是	|回执地址
timestamp|	String	|是	|时间戳

#### 1.9.4 返回字段：
|名称	|类型	|说明|
| ------- | ------- |------- |
spid	|String	|发送账号
status	|String	|提交状态

#### 1.9.5 返回示例：
```
{
    "spid":"XXX",
    "status":"0",
}

```


### 1.10 语音明细推送
#### 1.10.1 接口地址：
http://ip:port/voice/callback（请接收方提供，可以接口修改也可人工配置）
#### 1.10.2 请求示例：
POST 请求   JSON格式
```
{
    "spid": "XXX",
    "extnumber":"100032030",
    "disnumber":"5294187456",
    "callnumber":"076986789012",
    "starttime":"2023-06-22 21:23:07",
    "answertime":"",
    "endtime":"2023-06-22 21:23:08",
    "duration":1,
    "billsec":0,
    "recordfile":"nil",
    "serverip":"119.8.185.241",
    "context":"callout",
    "method":"2",
    "uuid":"r-UtsZipPwa7IQBdBmjImc4VuP6RrJSB",
    "fileurl":"http://funvoip.com:8000/api/v1/call/record/file/20221029210515_50963088514_10004560179.mp3",
    "customuuid":"0"
}
```

#### 1.10.3 请求参数：

| 名称|类 型| 必填|说明 |
| -| ---- |--- |----- |
|spid|String	|是	|发送账号
|extnumber|String	|是	|坐席号
|disnumber|String	|是	|主叫号码
|callnumber|String	|是	|被叫号码
|starttime|String|	是|	呼叫时间
|answertime|String	|否	|接通时间
|endtime|String|	否|	挂机时间
|duration|String|	否|	接通等待时长
|billsec|String|	否|	通话时长
|recordfile|String|	否|	录音文件名
|serverip|String|	否|	系统 ip
|context|String|	否|	呼叫方向 callin 呼入 callout 呼出
|method|String|	否|	拨打方式 2 手拨 3 接口拨打
|uuid|String|	否|	通话 uuid
|fileurl|String|	否|	录音在线url地址
|customuuid|String|	否|	客户自定义参数

### 1.11 语音余额查询
#### 1.11.1 接口地址：
http://ip:port/voice/balance/v3
#### 1.11.2 请求示例：
POST 请求   JSON格式
```
{
    "spid":"XXX",
    "pwd":"XXX",
    "timestamp":"0901203005"
}
```
#### 1.11.3 请求参数：
| 名称|类 型| 必填|说明 |
| -| ---- |--- |----- |
|spid	|String	|是|	发送账号|
|pwd	|String	|是	|密码|
|timestamp	|String|	是	|时间戳|

#### 1.11.4 返回字段：
|名称	|类型	|说明|
| ------- | ------- |------- |
|spid|	String|	发送账号|
|status	|String|	提交状态|
|balance|	String|	余额（秒）|

#### 1.11.5 返回示例：

```
{
    "spid":"XXX",
    "status":"0",
    "balance":"9999"
}
```
### 1.12 语音明细查询
#### 1.12.1 接口地址：
http://ip:port/voice/detail/query
#### 1.12.2 请求示例：
POST 请求   JSON格式
```
{
    "spid":"XXX",
    "pwd":"XXX",
    "callid":"5180132024926408402",
    "timestamp":"1658199144"
}
```
#### 1.12.3 请求字段：
| 名称|类 型| 必填|说明 |
| -| ---- |--- |----- |
|spid	|String	|是|	发送账号|
|pwd	|String	|是	|密码|
|timestamp	|String|	是	|时间戳|
|callid |String|	是	|流水号|



#### 1.12.4 返回字段：

| 名称|类 型| 必填|说明 |
| -| ---- |--- |----- |
|spid|String	|是	|发送账号
|extnumber|String	|是	|坐席号
|disnumber|String	|是	|主叫号码
|callnumber|String	|是	|被叫号码
|starttime|String|	是|	呼叫时间
|answertime|String	|否	|接通时间
|endtime|String|	否|	挂机时间
|duration|String|	否|	接通等待时长
|billsec|String|	否|	通话时长
|recordfile|String|	否|	录音文件名
|serverip|String|	否|	系统 ip
|context|String|	否|	呼叫方向 callin 呼入 callout 呼出
|method|String|	        否|     拨打方式 2 手拨 3 接口拨打
|uuid|String|	        否|	通话 uuid
|fileurl|String|	否|	录音在线url地址
|customuuid|String|	否|	客户自定义参数

#### 1.12.5 返回示例：
```
{
    "spid": "XXX",
    "extnumber":"100032030",
    "disnumber":"5294187456",
    "callnumber":"076986789012",
    "starttime":"2023-06-22 21:23:07",
    "answertime":"",
    "endtime":"2023-06-22 21:23:08",
    "duration":1,
    "billsec":0,
    "recordfile":"nil",
    "serverip":"119.8.185.241",
    "context":"callout",
    "method":"2",
    "uuid":"r-UtsZipPwa7IQBdBmjImc4VuP6RrJSB",
    "fileurl":"http://funvoip.com:8000/api/v1/call/record/file/20221029210515_50963088514_10004560179.mp3",
    "customuuid":"0"
}
```