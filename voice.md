## 语音HTTP接口说明


### 3.1、语音模板生成
#### 3.1.1 接口地址：
http://ip:port/voice/template/create/v3
#### 3.1.2 请求示例：
POST 请求   JSON格式
```
{
    "spid":"XXX",
    "pwd":"XXX",
    "tname":"验证码",
    "type":"TXT",
    "tcontent":"尊敬的{变量1}，您本次登录平台验证码为：{变量2}，两分钟内有效",
    "timestamp":"1658199144"
}

```


#### 3.1.3 请求参数：

| 名称|类 型| 必填|说明 |
| -| ---- |--- |----- |
| spid|String	|是	|发送账号|
|pwd	|String	|是	|密码，见特别说明1|
|tname	|String|	是|	模板名称|
|type	|String	|是	|模板类型(TXT,WAV)WAV-语音通知，TXT-支持语音验证码
|tcontent	|String	|是	|1、模板如需变量，请在模板文本相应位置插入变量， 音频文件格式仅支持采用 pcm 编码的 wav 格式音频文件，比特率：16位，音频采样率： 8000（单声道）、44100（立体声） ；请将音频文件控制在 1 分钟以内，大小控制在 8 MB以内;2、尊敬的{变量1}，您本次登录平台验证码为：{变量2}，两分钟内有效|
|timestamp	|String	|是|	时间戳|
|lang	|String|	是	|语言代码，TXT时使用，目前只支持英文|

●语言代码

| code	|说 明 |
| ------- | ------- |
|zh	|中文|
|en	|英文|
|es|	西语|

特别说明1：
密文传输加密规则：
pwd = MD5(spid + 固定字符串(00000000) + pwd(明文) + timestamp), timestamp请传当前发送时间，否则可能超过有效期，校验不通过。
#### 3.1.4 返回字段：

|名称	|类型	|说明|
| ------- | ------- |------- |
|spid|	String	|发送账号|
|status	|String	|提交状态（参考提交状态错误码对照表）|
|tcode	|String	|模板编码|

#### 3.1.5 返回示例：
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

### 3.2、语音模板查询

#### 3.1.1 接口地址：
http://ip:port/voice/template/state/v3
#### 3.2.2 请求示例：
POST 请求   JSON格式
```
{
    "spid":"XXX",
    "pwd":"XXX",
    "tcode":"code10000152",
    "timestamp":"1658199144"
}
```
#### 3.2.3 请求参数：
| 名称|类 型| 必填|说明 |
| -| ---- |--- |----- |
|spid	|String	|是	|发送账号
|pwd	|String|	是|	密码
|tcode	|String	|是	|模板编码
|timestamp|	String	|是|	时间戳

#### 3.2.4 返回字段：
|名称	|类型	|说明|
| ------- | ------- |------- |
|spid|	String|	发送账号
|status	|String|	提交状态（参考提交状态错误码对照表）
|desc	|String	|状态描述
|auditstatus|	String	|审核状态 1-审核通过 2-审核不通过 3-审核中 4-禁用
|tcode|	String|	模板编码
lang	|String|	语言代码

#### 3.2.5 返回示例：
```
{
    "spid": "XXX",
    "tcode": "code10000152",
    "auditstatus":"3",
    "lang": "en",
    "status": "0"
}
```

### 3.3、语音通知发送
#### 3.3.1 接口地址：
http://ip:port/voice/sendnotice/v3
#### 3.3.2 请求示例：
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
#### 3.3.3 请求参数：
| 名称|类 型| 必填|说明 |
| -| ---- |--- |----- |
spid	|String	|是	|发送账号
pwd	|String	|是	|密码
phones|	String	|是	|短信接收号码,最大1000条,英文逗号分割
tcode	|String	|是	|模板编码
timestamp|	String	|是|	时间戳
sid	|String	|否	|自定义流水号（1-24位数字+字母）

#### 3.3.4 返回字段：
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

#### 3.3.5 返回示例：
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

### 3.4、语音验证码发送
#### 3.4.1 接口地址：
http://ip:port/voice/sendotp/v3
#### 3.4.2 请求示例：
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
#### 3.4.3 请求参数：
| 名称|类 型| 必填|说明 |
| -| ---- |--- |----- |
spid	|String	|是	|发送账号
pwd	|String	|是	|密码
phone	|String|	是|	短信接收号码,单个号码
tcode	|String	|是	|模板编码（必须配合模板编码，且模板为TXT类型）
vcode	|String	|是	|4-8位数字，124564  
tpra	|String	|否	|变量  { “{变量1}”：“5“，{ “{变量2}”：“2“}}
timestamp	|String|	是|	时间戳
sid	|String	|否	|自定义流水号（1-24位数字+字母）

#### 3.4.4 返回字段：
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
msgid	|String	|流水号

#### 3.4.5 返回示例：
```
{
    "results": [
        {
            "msgid": "5180132024926408402",
            "phone": "0062862565898"
        },
        {
            "msgid": "5180132024926408403",
            "phone": "0062862565866"
        }
    ],
    "sid": "123",
    "spid": "XXX",
    "desc": "发送成功",
    "status": "0"
}
```


### 3.5、回执地址配置
#### 3.5.1 接口地址：
http://ip:port/voice/callback/v3
#### 3.5.2 请求示例：
POST 请求   JSON格式
```
{
    "spid":"XXX",
    "pwd":"XXX",
    "voicecallback":"http://ip:port/voice/callback",
    "timestamp":"0901203005"
}
```
#### 3.5.3 请求参数：
| 名称|类 型| 必填|说明 |
| -| ---- |--- |----- |
spid	|String|	是|	发送账号
pwd	|String	|是	|密码
voicecallback	|String	|是	|回执地址
timestamp|	String	|是	|时间戳

#### 3.5.4 返回字段：
|名称	|类型	|说明|
| ------- | ------- |------- |
spid	|String	|发送账号
status	|String	|提交状态

#### 3.5.5 返回示例：
```
{
    "spid":"XXX",
    "status":"0",
}

```


### 3.6、回执推送
#### 3.6.1 接口地址：
http://ip:port/voice/callback（请接收方提供，可以接口修改也可人工配置）
#### 3.6.2 请求示例：
POST 请求   JSON格式
```
{
	"spid": "XXX",
	"total": "2",
	"data": [{
        "callid":"10001245",
		"extnumber": "100032030",
		"disnumber": "5294187456",
		"phone": "0062862565898",
        "duration": "0",
        "hangup": "404",
		"sid": "123"
	}, {
        "callid":"10001246",
		"extnumber": "100032030",
		"disnumber": "5294187456",
		"phone": "0062862565899",
        "duration": "10",
        "hangup": "200",
		"sid": "123"
	}]
}
```

#### 3.6.3 请求参数：
| 名称|类 型| 必填|说明 |
| -| ---- |--- |----- |
spid	|String	|是	|发送账号
total	|String	|是	|总条数
data|	JSON	|是	|回执明细

data结构：

| 名称|类 型| 必填|说明 |
| -| ---- |--- |----- |
|callid	|String	|是	|流水号
|extnumber	|String	|是	|坐席号
|disnumber	|String	|是	|主叫号码
|phone	|String	|是	|被叫号码
|duration	|String|	是|	通话时长
|hangup	|String	|否	|挂断原因
|sid	|String|	否|	自定义流水号


### 3.7、余额查询
#### 3.7.1 接口地址：
http://ip:port/voice/balance/v3
#### 3.7.2 请求示例：
POST 请求   JSON格式
```
{
    "spid":"XXX",
    "pwd":"XXX",
    "timestamp":"0901203005"
}
```
#### 3.7.3 请求参数：
| 名称|类 型| 必填|说明 |
| -| ---- |--- |----- |
|spid	|String	|是|	发送账号|
|pwd	|String	|是	|密码|
|timestamp	|String|	是	|时间戳|

#### 3.7.4 返回字段：
|名称	|类型	|说明|
| ------- | ------- |------- |
|spid|	String|	发送账号|
|status	|String|	提交状态|
|balance|	String|	余额（秒）|

#### 3.7.5 返回示例：

```
{
    "spid":"XXX",
    "status":"0",
    "balance":"9999"
}
```
