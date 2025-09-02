## SMS HTTP interface description


### 1.1 SMS sending
> #### 1.1.1 Interface address:
http://ip:port/sms/send/v3
> #### 1.1.2 Request example:

POST request JSON format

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


> #### 1.1.3 Request parameters:

| Name| Type| Required| Description|
|---|---|---|---|
| spid |String| yes| sending account|
| pwd |String| Yes| Password, see Special Note 1|
| phones|String | Yes| SMS receiving numbers, up to 1000, separated by commas|		
|message| 	String|Yes|SMS content (UTF-8 encoded and converted to hexadecimal) For example: Hello world, after encoding, it becomes 48656C6C6F20776F726C64|
|timestamp 	|String|Yes|Timestamp|
| sid 	|String|No|Custom serial number (1-24 digits + letters)|
| senderid | 	String|No|Specify senderid to send|
|email| 	String|No|Email address, for example: xxx.@example.com|

Special Note 1:
Ciphertext transmission encryption rules:
pwd = MD5( spid + fixed string (00000000) + pwd (plain text) + timestamp), please enter the current sending time for timestamp, otherwise it may exceed the validity period and fail the verification.
> #### 1.1.4 Return fields:

|Name| 	Type|Description|
|---|---|---|
| spid 	|String|Sending account|
|status 	|String|Submission status (refer to the submission status error code comparison table)|
|desc 	|String|Status description|
| sid 	|String|Custom serial number|
|results| 	String|Returns the serial number and number comparison set|

results

|Name| 	Type|Description|
|---|---|---|
|phone| 	String|Mobile phone number|
| msgid | 	String|Serial number|

> #### 1.1.5 Return example:

```
{
"results": [
{
"msgid": "5180132024926408402",
"phone": "0062862565898"
},
{
"msgid ": "5180132024926408403",
"phone": "0062862565866"
}
],
"sid": "123",
"spid": "XXX",
"desc": "Sent successfully",
"status": "0"
}
   
```
### 1.2 SMS backfill
> #### 1.2.1 Interface address:
http://ip:port/sms/fallback/v3
> #### 1.2.2 Request example:

POST request JSON format

```
{
"spid":"XXX",
"pwd":"XXX",
"phone":"0062862565898",
"msgid":"123",
"timestamp":"1658199144"
}
```


> #### 1.2.3 Request parameters:

| Name| Type| Required| Description|
|---|---|---|---|
| spid | String | Yes | Sending account |
| pwd | String | Yes | Password |
|timestamp | String | yes | timestamp |
| msgid | String | Yes | Send the returned sequence of submission |
|phone | String | No | Number (one of the two must be filled in) |


Special Note 1:
Ciphertext transmission encryption rules:
pwd = MD5( spid + fixed string (00000000) + pwd (plain text) + timestamp), please enter the current sending time for timestamp, otherwise it may exceed the validity period and fail the verification.
> #### 1.2.4 Return fields:

|Name| 	Type|Description|
|---|---|---|
| spid 	|String|Sending account|
|status 	|String|Submission status (refer to the submission status error code comparison table)|

> #### 1.2.5 Return example:

```
{
"spid": "XXX",
"status": "0"
}
   
```
### 1.3 Balance Query

> #### 1.3.1 Interface address:
http://ip:port/sms/balance/v3
> #### 1.3.2 Request example:
POST request JSON format

```
{
"spid":"XXX",
"pwd":"XXX",
"timestamp":"0901203005"
}
```


> #### 1.3.3 Request parameters:

| Name| Type| Required| Description|
|---|---|---|---|
| spid 	|String|Yes|Sending account|
| pwd 	|String|Yes|Password|
|timestamp| 	String|Yes|Timestamp|

> #### 1.3.4 Return fields:

|Name 	|Type|Description|
|---|---|---|
| spid 	|String|Sending account|
|status 	|String|Submission status|
|balance| 	String|Balance (number of items)|

> #### 1.3.5 Return example:

```
{
"spid":"XXX",
"status":"0",
"balance":"9999"
}
```


### 1.4 Receipt Push

> #### 1.4.1 Interface address:
http://ip:port/sms/rptrecevie (receiver please provide)
> #### 1.4.2 Request example:
POST request JSON format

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



> #### 1.4.3 Request parameters:

| Name| Type| Required| Description|
|---|---|---|---|
| spid | 	String|Yes|Sending account|
| msgid 	|String|Yes|Return serial number|
|phone 	|String|Yes|Mobile phone number|
| errcode | 	String|Yes|Receipt error code (refer to the Receipt Report Error Code Comparison Table)|
| sid 	|String|No|Custom serial number|
|total| 	String| Yes|total number|
|price 	|String|Yes|price|

price
|Name 	|Type|Description|
|---|---|---|
| unitprice 	|String|unitprice|
| urrency 	|String|Currency|

### 1.5 Uplink push

> #### 1.5.1 Interface address:
http://ip:port/sms/morecevie (Please provide by the recipient)
> #### 1.5.2 Request example:
POST request JSON format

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



> #### 1.5.3 Request parameters:

| Name| Type| Required| Description|
|---|---|---|---|
| spid | 	String|Yes|Sending account|
| total|String | 	Yes|total number|
| mos|json | 	yes | upline detail |


mos
| Name| Type| Required| Description|
|---|---|---|---|
|message| 	String|Yes|Content|
| phone|String | 	Yes|mobile phone number|
| spno|String | 	Yes|Channel number|
| msgid|String | 	Yes|Serial number|



### 1.6 Number Detection Interface

> #### 1.6.1 Interface address:
http://ip:port/sms/phonenumber/check/v3
> #### 1.6.2 Request example:

POST request JSON format

`{`
`"spid":"XXX ",`
`"pwd":"XXX ",`
`"phone":"006211111111",`
`"timestamp":"0901203005"`
`}`

> #### 1.6.3 Request parameters:

| Name| Type| Required| Description|
|---|---|---|---|
| spid 	String|Yes|Sending account|
| pwd | 	String|Yes|Password, see Special Note 1:|
|timestamp| 	String|Yes|Timestamp|
|phone| 	String|Yes|Detection number|

Special Note 1:
Ciphertext transmission encryption rules:
pwd = MD5( spid + fixed string (00000000) + pwd (plain text) + timestamp), please enter the current sending time for timestamp, otherwise it may exceed the validity period and fail the verification.
> #### 1.6.4 Return fields:

|Name 	|Type|Description|
|---|---|---|
| spid 	|String|Sending account|
| msgid 	|String|Return serial number|
|status| 	String|Submission status (refer to the submission status error code comparison table)|
|des| 	String|Status description|

> #### 1.6.5 Return example:

```
{
	"msgid": "5180132024926408402",
	"spid": "TESTHZ",
	"status": "0",
	"des": "ACCEPTD"
}
```



### 1.7 Number detection status query interface

> #### 1.7.1 Interface address:
http://ip:port/sms/phonenumber/query/v3
> #### 1.7.2 Request example:
POST request JSON format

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


> #### 1.7.3 Request parameters:

| Name| Type| Required| Description|
|---|---|---|---|
| spid 	|String|Yes|Sending account|
| pwd | 	String|Yes|Password|
|timestamp| 	String|No|Timestamp (must be transmitted when the password is encrypted)|
|phone| 	String|No|Detection number|
| msgid 	|String|No|Serial number (response during detection)|
| begintime 	|String|Yes|Start time|
| endtime | 	String|Yes|End time|
| currentpage | 	String|No|Current page (default is 1 if not passed)|
|size| 	String|No|Number of entries per page (default is 20 if not specified)|

Special Note 1:
Ciphertext transmission encryption rules:
pwd = spid + fixed string (00000000) + pwd (plain text) + timestamp, then MD5 encrypted.
Please pass the current sending time as the timestamp, otherwise it may exceed the validity period and fail the verification.

> #### 1.7.4 Return fields:

|Name| 	Type|Description|
|---|---|---|
|success 	| boolean 	|query status|
|message 	|String| return description|
|result 	|String|Return object|

Result
| Name| Type| Description|
|---|---|---|
|current 	|int|Current page|
|total| 	int|total|
|size| 	int|Number of entries per page|
|records| 	list|query result set|

records
| Name| Type| Description|
|---|---|---|
|phone 	|String|number|
| msgid 	|String|serial number|
|status 	|String|Detection status|
| statusdes 	|String| status description|
| checktime 	|String|Check time|

> #### 1.7.5 Return example:

```
{
	"message": "Success",
	"result": {
		"current": 1,
		"records": [{
			"checktime": "2022-02-18 15:03:49",
			"phone": "006281238967146",
			"msgid": "8150316007295224508",
			"status": 1,
			"statusdes": "success"
		}, {
			"checktime": "2022-02-18 14:33:48",
			"phone": "006281238967146",
			"msgid": "8143347007809635195",
			"status": -1,
			"statusdes": "check fail"
		}],
		"size": 20,
		"total": 2
	},
	"success": true
}
```


status detection status
|Status| 	Description|
|---|---|
|0| 	Checking|
|-1	|Check fail|
|1 	|success|
|404| 	No number|
|-7 	|User busy|
|-8| 	Shutdown|
|-9| 	Not in service area|
|-80| 	Temporarily unavailable|


### 1.8 Corp Balance Query

> #### 1.8.1 Interface address:
http://ip:port/corp/balance/v3
> #### 1.8.2 Request example:
POST request JSON format

```
{
"spid":"XXX",
"pwd":"XXX",
"timestamp":"0901203005"
}
```


> #### 1.8.3 Request parameters:

| Name| Type| Required| Description|
|---|---|---|---|
| spid 	|String|Yes|Sending account|
| pwd 	|String|Yes|Password|
|timestamp| 	String|Yes|Timestamp|

> #### 1.8.4 Return fields:

|Name 	|Type|Description|
|---|---|---|
| spid 	|String|Sending account|
|status 	|String|Submission status|
|balance| 	String|Balance (amount of money)|

> #### 1.8.5 Return example:

```
{
"spid":"XXX",
"status":"0",
"balance":"9999"
}
```

### 1.9 Error code table

> #### 1.9.1 Submission Status Error Code Comparison Table

|Error status 	|Error description|
|---|---|
|0/ACCEPTD 	|Submission successful|
|-1 	|Wrong account or password|
|-2 	|Illegal number exists|
|-3 	| Deduction failed |
|-4 	|Number is empty|
|-5 	|Content is empty|
|-6 	|Unsigned|
|-7 	|Channel allocation error|
|-8 	|Insufficient balance|
|-9 	|Duplicate number|
|-10 	|Number is empty|
|-11 	|The number of sending times is limited|
|-12 	|Illegal request IP|
|-13 	|Command error|
|-14 	|Custom transaction error (1-24 digits + letters)|
|-15 	|Wrong time range|
|-16| 	Wrong encryption password|
|-100| 	Unknown error|

> #### 1.9.2 Receipt Report Error Code Comparison Table

|Error status|Error description|
|---|---|
|0/DELIVRD 	|SMS sent to mobile phone|
|EXPIRED 	|SMS expired|
|DELETED 	|The message was deleted|
|UNDELIV 	|UNDELIV|
|UNKNOWN 	| Status unknown|
|REJECTD 	|SMS rejected|
|ACCEPTD 	|API interface message received|
|REJECTD 	|API interface message rejected|

### 1.10, JAVA call sending example


```
import com.alibaba .fastjson.JSON ;

import java.io.BufferedReader ;
import java.io.IOException ;
import java.io.InputStream ;
import java.io.InputStreamReader ;
import java.net.HttpURLConnection ;
import java.net.URL;
import java.security .MessageDigest ;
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
