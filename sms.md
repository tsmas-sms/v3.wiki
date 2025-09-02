## 短信HTTP接口说明


### 1.1 短信发送
> #### 1.1.1 接口地址：
          http://ip:port/sms/send/v3
> #### 1.1.2 请求示例：

POST 请求   JSON格式

```
{
    "spid":"XXX",
    "pwd":"XXX",
    "phones":"0062862565898,0062862565866",
    "message":"48656C6C6F20776F726C64",
    "sid":"123",
    "timestamp":"1658199144",
    "senderid":"UNICO",
    "email":"xxx.@example.com"
}
```


> #### 1.1.3 请求参数：

| 名称  | 类型  | 必填  | 说明  |
|---|---|---|---|
| spid |String| 是  | 发送账号  |
| pwd  |String| 是  | 密码，见特别说明1|
| phones|String| 是|  短信接收号码,最大1000条,英文逗号分割 |		
|message|	String	|是|	短信内容（UTF-8编码后转16进制）例如：Hello world，经过编码后变成48656C6C6F20776F726C64|
|timestamp	|String	|是|	时间戳|
|sid	|String	|否	|自定义流水号（1-24位数字+字母）|
|senderid|	String	|否	|指定senderid发送|
|email|	String	|否	|邮箱 例如：xxx.@example.com|

特别说明1：
密文传输加密规则：
pwd = MD5(spid + 固定字符串(00000000) + pwd(明文) + timestamp), timestamp请传当前发送时间，否则可能超过有效期，校验不通过。
> #### 1.1.4 返回字段：

|名称|	类型|	说明|
|---|---|---|
|spid	|String|	发送账号|
|status	|String	|提交状态（参考提交状态错误码对照表）|
|desc	|String	|状态描述|
|sid	|String	|自定义流水号|
|results|	String|	返回流水号和号码对照集合|

results

|名称|	类型|	说明|
|---|---|---|
|phone|	String|	手机号码|
|msgid|	String|	流水号|

> #### 1.1.5 返回示例：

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
### 1.2 短信回填
> #### 1.2.1 接口地址：
          http://ip:port/sms/fallback/v3
> #### 1.2.2 请求示例：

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


> #### 1.2.3 请求参数：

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
> #### 1.2.4 返回字段：

|名称|	类型|	说明|
|---|---|---|
|spid	|String|	发送账号|
|status	|String	|提交状态（参考提交状态错误码对照表）|

> #### 1.2.5 返回示例：

```
{
    "spid": "XXX",
    "status": "0"
}
   
```
### 1.3 余额查询

> #### 1.3.1 接口地址：
http://ip:port/sms/balance/v3
> #### 1.3.2 请求示例：
POST 请求   JSON格式

```
{
    "spid":"XXX",
    "pwd":"XXX",
    "timestamp":"0901203005"
}
```


> #### 1.3.3 请求参数：

| 名称  | 类型  | 必填  | 说明  |
|---|---|---|---|
|spid	|String|	是|	发送账号|
|pwd	|String	|是|	密码|
|timestamp|	String|	是|	时间戳|

> #### 1.3.4 返回字段：

|名称	|类型|	说明|
|---|---|---|
|spid	|String	|发送账号|
|status	|String	|提交状态|
|balance|	String	|余额（条数）|

> #### 1.3.5 返回示例：

```
{
    "spid":"XXX",
    "status":"0",
    "balance":"9999"
}
```


### 1.4 回执推送

> #### 1.4.1 接口地址：
http://ip:port/sms/rptrecevie（请接收方提供）
> #### 1.4.2 请求示例：
POST 请求   JSON格式

```
{
	"errcode": "DELIVRD",
	"msgid": "XXX",
	"phone": "0062862565898",
	"price": {
		"currency": "RMB",
		"unitprice": "0.006"
	},
	"sid": "123",
	"spid": "XXX",
	"total": "1"
}
```



> #### 1.4.3 请求参数：

| 名称  | 类型  | 必填  | 说明  |
|---|---|---|---|
|spid|	String	|是|	发送账号|
|msgid	|String|	是	|返回流水号|
|phone	|String|	是	|手机号码|
|errcode|	String|	是	|回执错误码（参考回执报告错误码对照表）|
|sid	|String|	否	|自定义流水号|
|total|	String|	是	|总条数|
|price	|String	|是|	价格|

price
|名称	|类型	|说明|
|---|---|---|
|unitprice	|String|	单价|
|urrency	|String	|币种|

### 1.5 上行推送

> #### 1.5.1 接口地址：
http://ip:port/sms/morecevie（请接收方提供）
> #### 1.5.2 请求示例：
POST 请求   JSON格式

```
{
	"spid": "XXX",
	"total": "2",
	"mos": [{
		"spno": "1065033",
		"message": "OK",
		"phone": "0062862565898",
                "msgid":"432123432523412"
		}, {
		"spno": "10650331",
		"message": "THANK YOU",
		"phone": "0062862565899",
                "msgid":"432123432523413"
		}]
}

```



> #### 1.5.3 请求参数：

| 名称  | 类型  | 必填  | 说明  |
|---|---|---|---|
|spid|	String	|是|	发送账号|
|total|String|	是	|总数|
|mos|json|	是	|上行详细|


mos
| 名称  | 类型  | 必填  | 说明  |
|---|---|---|---|
|message|	String	|是|	内容|
|phone|String|	是	|手机号码|
|spno|String|	是	|通道号|
|msgid|String|	是	|流水号|



### 1.6 号码检测

> #### 1.6.1 接口地址：
http://ip:port/phonenumber/check/v3
> #### 1.6.2 请求示例：

POST 请求   JSON格式

`{`
    `"spid":"XXX",`
    `"pwd":"XXX",`
    `"phone":"006211111111"，`
    `"timestamp":"0901203005"`
`}`

> #### 1.6.3 请求参数：

| 名称  | 类型  | 必填  | 说明  |
|---|---|---|---|
|spid	String|	是	|发送账号|
|pwd|	String|	是	|密码，见特别说明1：|
|timestamp|	String|	是|	时间戳|
|phone|	String|	是|	检测号码|

特别说明1：
密文传输加密规则：
pwd = MD5(spid + 固定字符串(00000000) + pwd(明文) + timestamp), timestamp请传当前发送时间，否则可能超过有效期，校验不通过。
> #### 1.6.4 返回字段：

|名称	|类型|	说明|
|---|---|---|
|spid	|String	|发送账号|
|msgid	|String	|返回流水号|
|status|	String|	提交状态（参考提交状态错误码对照表）|
|des|	String	|状态描述|

> #### 1.6.5 返回示例：

```
{
	"msgid": "5180132024926408402",
	"spid": "TESTHZ",
	"status": "0",
	"des": "ACCEPTD"
}
```



### 1.7 号码检测状态查询

> #### 1.7.1 接口地址：
http://ip:port/phonenumber/query/v3
> #### 1.7.2 请求示例：
POST 请求   JSON格式

```
{
    "spid":"XXX",
    "pwd":"XXX",
    "phone":"0062862565898",
    "msgid":"123",
    "begintime":"2022-02-13 00:00:00",
    "endtime":"2022-02-25 23:59:59"
}
```


> #### 1.7.3 请求参数：

| 名称  | 类型  | 必填  | 说明  |
|---|---|---|---|
|spid	|String|	是|	发送账号|
|pwd|	String	|是	|密码|
|timestamp|	String	|否	|时间戳（密码密文传输时必传）|
|phone|	String	|否	|检测号码|
|msgid	|String	|否	|流水号（检测时响应的）|
|begintime	|String|	是|	开始时间|
|endtime|	String	|是	|结束时间|
|currentpage|	String	|否	|当前页（不传默认为1）|
|size|	String|	否|	每页条数（不传默认为20）|

特别说明1：
密文传输加密规则：
pwd = spid + 固定字符串(00000000) + pwd(明文) + 时间戳，再进行MD5加密.
时间戳请传当前发送时间，否则可能超过有效期，校验不通过。

> #### 1.7.4 返回字段：

|名称|	类型|	说明|
|---|---|---|
|success	|boolean	|查询状态|
|message	|String	返回描述|
|result	|String|	返回对象|

result
| 名称  | 类型   | 说明  |
|---|---|---|
|current	|int	|当前页|
|total|	int|	总数|
|size|	int|	每页条数|
|records|	list|	查询结果集|

records
| 名称  | 类型   | 说明  |
|---|---|---|
|phone	|String	|号码|
|msgid	|String	|流水号|
|status	|String	|检测状态|
|statusdes	|String	状态描述|
|checktime	|String|	检测时间|

> #### 1.7.5 返回示例：

```
{
	"message": "成功",
	"result": {
		"current": 1,
		"records": [{
			"checktime": "2022-02-18 15:03:49",
			"phone": "006281238967146",
			"msgid": "8150316007295224508",
			"status": 0,
			"statusdes": "检测中"
		}, {
			"checktime": "2022-02-18 14:33:48",
			"phone": "006281238967146",
			"msgid": "8143347007809635195",
			"status": -1,
			"statusdes": "检测失败"
		}],
		"size": 20,
		"total": 2
	},
	"success": true
}
```

### 1.8 企业余额查询

> #### 1.8.1 接口地址：
http://ip:port/corp/balance/v3
> #### 1.8.2 请求示例：
POST 请求   JSON格式

```
{
    "spid":"XXX",
    "pwd":"XXX",
    "timestamp":"0901203005"
}
```


> #### 1.8.3 请求参数：

| 名称  | 类型  | 必填  | 说明  |
|---|---|---|---|
|spid	|String|	是|	发送账号|
|pwd	|String	|是|	密码|
|timestamp|	String|	是|	时间戳|

> #### 1.8.4 返回字段：

|名称	|类型|	说明|
|---|---|---|
|spid	|String	|发送账号|
|status	|String	|提交状态|
|balance|	String	|余额（金额）|

> #### 1.8.5 返回示例：

```
{
    "spid":"XXX",
    "status":"0",
    "balance":"9999"
}
```

status  检测状态
|状态|	描述|
|---|---|
|0      |检测中|
|-1     |检测失败|
|1	|检测成功|
|404    |空号|
|-7	|用户忙|
|-8|	关机|
|-9|	不在服务区|
|-80|	暂时无法接通|
### 1.9 错误码表

> #### 1.9.1 提交状态错误码对照表

|错误状态	|错误描述|
|---|---|
|0/ACCEPTD	|提交成功|
|-1	|账号或者密码错误|
|-2	|存在非法号码|
|-3	|扣费失败|
|-4	|号码为空|
|-5	|内容为空|
|-6	|未报备签名|
|-7	|通道分配错误|
|-8	|余额不足|
|-9	|号码重复|
|-10	|号码为空|
|-11	|发送次数受限|
|-12	|非法请求IP|
|-13	|命令错误|
|-14	|自定义流水错误（1-24位数字+字母）|
|-15	|时间范围错误|
|-16|	加密密码错误|
|-100|	未知错误|

> #### 1.9.2 回执报告错误码对照表

|错误状态|错误描述|
|---|---|
|0/DELIVRD	|短信送到手机|
|EXPIRED	|短信过期|
|DELETED	|短信被删除|
|UNDELIV	|无法投递|
|UNKNOWN	|状态不知|
|REJECTD	|短信被拒绝|
|ACCEPTD	|API接口消息被接收|
|REJECTD	|API接口消息被拒绝|

### 1.10、JAVA调用发送示例


```
import com.alibaba.fastjson.JSON;

import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStream;
import java.io.InputStreamReader;
import java.net.HttpURLConnection;
import java.net.URL;
import java.security.MessageDigest;
import java.security.NoSuchAlgorithmException;
import java.text.SimpleDateFormat;
import java.util.Date;
import java.util.HashMap;
import java.util.Map;
import java.util.Vector;
import javax.net.ssl.HostnameVerifier;
import javax.net.ssl.HttpsURLConnection;
import javax.net.ssl.SSLSession;
/**
 *
 * @ClassName: SmsSendDemo
 * @Description: 发送代码示例
 * @Copyright: Copyright (c) 2010
 * @date 2020-8-27 下午04:58:40
 * @version V1.0
 */
public class SmsSendDemo {
    static final String CIPHER = "00000000";
    public static void main(String[] args) {
        String formats = "yyyyMMddHHmmss";
        String msg = "Hello world";
        String phone = "0062812565888";
        String url = "http://xx.xx.xx.xx:port/sms/send/v3";
        String spid = "CHTEST";
        String pwd = "123456";
        SimpleDateFormat sdf = new SimpleDateFormat("yyyyMMddHHmmss");
        String currenttime = sdf.format(new Date());
        try {
            String unixtime = Date2TimeStamp(currenttime, formats);
            String md5pwd = encryptPwd(spid, pwd, unixtime);
            String newmsg = encodeHex(msg.getBytes("UTF-8"));
            HttpRequester request = HttpRequester.INS;

            Map<String, String> map = new HashMap<String, String>();
            map.put("spid",spid);
            map.put("pwd",md5pwd);
            map.put("phones",phone);
            map.put("message",newmsg);
            map.put("timestamp",unixtime);

            String str = JSON.toJSONString(map);
            System.out.println(str);

            Map<String, String> propertys = new HashMap<String, String>();
            propertys.put("content-type", "application/json");
            //HttpRespons hr1 = request.send(str, "POST", null, propertys, "", "UTF-8");
            //String res = hr1.getContent();
            //System.out.println(res);
        }
        catch (Exception e) {
            e.printStackTrace();
        }
    }

    public static final String encodeHex(byte[] bytes) {
        char[] Digit = {'0',
                '1',
                '2',
                '3',
                '4',
                '5',
                '6',
                '7',
                '8',
                '9',
                'A',
                'B',
                'C',
                'D',
                'E',
                'F'};

        char[] ob = new char[bytes.length * 2];
        for (int i = 0; i < bytes.length; i++) {
            ob[i * 2] = Digit[(bytes[i] >>> 4) & 0X0F];
            ob[i * 2 + 1] = Digit[bytes[i] & 0X0F];
        }
        return new String(ob);
    }
    public static String Date2TimeStamp(String dateStr, String format) {
        try {
            SimpleDateFormat sdf = new SimpleDateFormat(format);
            return String.valueOf(sdf.parse(dateStr).getTime() / 1000);
        }
        catch (Exception e) {
            e.printStackTrace();
        }
        return "";
    }
    public static String encryptPwd(String user, String password, String timestamp) {
        try {
            String passwordStr = user.toUpperCase() + CIPHER + password + timestamp;
            // 对密码进行加密
            return getMD5Str(passwordStr);
        }
        catch (Exception e) {
            return password;
        }
    }
    private static String getMD5Str(String str) {
        MessageDigest messageDigest;
        try {
            messageDigest = MessageDigest.getInstance("MD5");
            messageDigest.reset();
            messageDigest.update(str.getBytes());
        }
        catch (NoSuchAlgorithmException e) {
            return null;
        }
        byte[] byteArray = messageDigest.digest();
        StringBuilder md5StrBuff = new StringBuilder();
        for (byte b : byteArray) {
            if (Integer.toHexString(0xFF & b).length() == 1) {
                md5StrBuff.append("0").append(Integer.toHexString(0xFF & b));
            } else {
                md5StrBuff.append(Integer.toHexString(0xFF & b));
            }
        }
        return md5StrBuff.toString();
    }
    public enum HttpRequester {
        INS;
        public HttpRespons send(String urlString,
                                String method,
                                Map<String, String> parameters,
                                Map<String, String> propertys,
                                String json,
                                String encode) throws IOException {
            HttpURLConnection urlConnection = null;
            boolean isjson = false;
            if (method.equalsIgnoreCase("GET") && parameters != null) {
                StringBuilder param = new StringBuilder(64);
                int i = 0;
                for (String key : parameters.keySet()) {
                    if (i == 0){
                        param.append("?");
                    }
                    else{
                        param.append("&");
                    }
                    param.append(key).append("=").append(parameters.get(key));
                    i++;
                }
                urlString += param;
            }
            URL url = new URL(urlString);
            if ("https".equalsIgnoreCase(url.getProtocol())) {
                try {
                    trustAllHttpsCertificates();
                }
                catch (Exception e) {
                    System.out.println(e.getMessage());
                }
                HttpsURLConnection.setDefaultHostnameVerifier(hv);
            }
            urlConnection = (HttpURLConnection) url.openConnection();
            urlConnection.setRequestMethod(method);
            urlConnection.setDoOutput(true);
            urlConnection.setDoInput(true);
            urlConnection.setUseCaches(false);
            urlConnection.setRequestMethod(method);
            urlConnection.setConnectTimeout(10 * 1000);
            urlConnection.setReadTimeout(10 * 1000);
            if (propertys != null){
                for (String key : propertys.keySet()) {
                    if ("application/json".equals(propertys.get(key))
                            || "application/json;charset=utf-8".equals(propertys.get(key))) {
                        isjson = true;
                    }
                    urlConnection.addRequestProperty(key, propertys.get(key));
                }
            }
            urlConnection.addRequestProperty("Connection", "close");
            if (method.equalsIgnoreCase("POST") && parameters != null) {
                StringBuilder param = new StringBuilder(64);
                for (String key : parameters.keySet()) {
                    param.append("&");                param.append(key).append("=").append(parameters.get(key));
                }
                if (isjson) {                urlConnection.getOutputStream().write(json.getBytes());
                } else {                  urlConnection.getOutputStream().write(param.toString().getBytes());
                }
                urlConnection.getOutputStream().flush();
                urlConnection.getOutputStream().close();
            }
            return this.makeContent(urlString, urlConnection, encode);
        }
        HostnameVerifier hv = new HostnameVerifier() {
            public boolean verify(String urlHostName, SSLSession session) {
                System.out.println("Warning: URL Host: "
                        + urlHostName
                        + " vs. "
                        + session.getPeerHost());
                return true;
            }
        };
        private static void trustAllHttpsCertificates() throws Exception {
            javax.net.ssl.TrustManager[] trustAllCerts = new javax.net.ssl.TrustManager[1];
            javax.net.ssl.TrustManager tm = new miTM();
            trustAllCerts[0] = tm;
            javax.net.ssl.SSLContext sc = javax.net.ssl.SSLContext.getInstance("SSL");
            sc.init(null, trustAllCerts, null);       javax.net.ssl.HttpsURLConnection.setDefaultSSLSocketFactory(sc.getSocketFactory());
        }
        static class miTM implements javax.net.ssl.TrustManager, javax.net.ssl.X509TrustManager {
            public java.security.cert.X509Certificate[] getAcceptedIssuers() {
                return null;
            }
            public boolean isServerTrusted(java.security.cert.X509Certificate[] certs) {
                return true;
            }
            public boolean isClientTrusted(java.security.cert.X509Certificate[] certs) {
                return true;
            }
            public void checkServerTrusted(java.security.cert.X509Certificate[] certs,
                                           String authType)
                    throws java.security.cert.CertificateException {
                return;
            }
            public void checkClientTrusted(java.security.cert.X509Certificate[] certs,
                                           String authType)
                    throws java.security.cert.CertificateException {
                return;
            }
        }

        private HttpRespons makeContent(String urlString,
                                        HttpURLConnection urlConnection,
                                        String encode) throws IOException {
            HttpRespons httpResponser = new HttpRespons();
            BufferedReader bufferedReader = null;
            try {
                InputStream in = urlConnection.getInputStream();
                bufferedReader = new BufferedReader(new InputStreamReader(in));
                httpResponser.contentCollection = new Vector<String>();
                StringBuilder temp = new StringBuilder(64);
                String line = bufferedReader.readLine();
                while (line != null) {
                    httpResponser.contentCollection.add(line);
                    temp.append(line).append("\r\n");
                    line = bufferedReader.readLine();
                }
                String ecod = urlConnection.getContentEncoding();
                if (ecod == null){
                    ecod = encode;
                }
                httpResponser.urlString = urlString;
                httpResponser.defaultPort = urlConnection.getURL().getDefaultPort();
                httpResponser.file = urlConnection.getURL().getFile();
                httpResponser.host = urlConnection.getURL().getHost();
                httpResponser.path = urlConnection.getURL().getPath();
                httpResponser.port = urlConnection.getURL().getPort();
                httpResponser.protocol = urlConnection.getURL().getProtocol();
                httpResponser.query = urlConnection.getURL().getQuery();
                httpResponser.ref = urlConnection.getURL().getRef();
                httpResponser.userInfo = urlConnection.getURL().getUserInfo();
                httpResponser.content = new String(temp.toString().getBytes(), ecod);
                httpResponser.contentEncoding = ecod;
                httpResponser.code = urlConnection.getResponseCode();
                httpResponser.message = urlConnection.getResponseMessage();
                httpResponser.contentType = urlConnection.getContentType();
                httpResponser.method = urlConnection.getRequestMethod();
                httpResponser.connectTimeout = urlConnection.getConnectTimeout();
                httpResponser.readTimeout = urlConnection.getReadTimeout();
                return httpResponser;
            }
            catch (IOException e) {
                throw e;
            }
            finally {
                if (bufferedReader != null) {
                    bufferedReader.close();
                }
                if (urlConnection != null) {
                    urlConnection.disconnect();
                }
            }
        }
    }
    static class HttpRespons {
        String urlString;
        int defaultPort;
        String file;
        String host;
        String path;
        int port;
        String protocol;
        String query;
        String ref;
        String userInfo;
        String contentEncoding;
        String content;
        String contentType;
        int code;
        String message;
        String method;
        int connectTimeout;
        int readTimeout;
        Vector<String> contentCollection;
        public String getContent() {
            return content;
        }
        public String getContentType() {
            return contentType;
        }
        public int getCode() {
            return code;
        }
        public String getMessage() {
            return message;
        }
        public Vector<String> getContentCollection() {
            return contentCollection;
        }
        public String getContentEncoding() {
            return contentEncoding;
        }
        public String getMethod() {
            return method;
        }
        public int getConnectTimeout() {
            return connectTimeout;
        }
        public int getReadTimeout() {
            return readTimeout;
        }
        public String getUrlString() {
            return urlString;
        }
        public int getDefaultPort() {
            return defaultPort;
        }
        public String getFile() {
            return file;
        }
        public String getHost() {
            return host;
        }
        public String getPath() {
            return path;
        }
        public int getPort() {
            return port;
        }
        public String getProtocol() {
            return protocol;
        }
        public String getQuery() {
            return query;
        }
        public String getRef() {
            return ref;
        }
        public String getUserInfo() {
            return userInfo;
        }
    }
}

```