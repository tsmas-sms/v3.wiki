## Voice HTTP interface description


### 1.1 Voice template generation
#### 1.1.1 Interface address:
http://ip:port/voice/template/create/v3
#### 1.1.2 Request example:
POST request JSON format
```
{
" spid ":"XXX",
" pwd ":"XXX",
" tname ":"Verification code",
" type":"TXT ",
" tcontent ":"Your verification code for this login is: {verification code}, valid for two minutes.",
"timestamp":"1658199144"
}

```


#### 1.1.3 Request parameters:

| Name| Type| Required| Description|
| -| ---- |--- |----- |
| spid|String 	|Yes|Sending account|
| pwd 	|String|Yes|Password, see Special Note 1|
| tname 	|String|Yes|Template name|
|type 	|String|Yes|Template type (TXT, WAV) WAV-voice notification, TXT-support voice verification code
| tcontent 	|String|Yes|1. WAV type uploads the audio file content in base64 encoding. The audio file format only supports wav format audio files encoded with pcm , bit rate: 16 bits, audio sampling rate: 8000 (mono), 44100 (stereo); please control the audio file to less than 1 minute and the size to less than 8 MB; 2. TXT type supports verification code, and the verification code variable position is reserved. The verification code for your login to the platform this time is: {verification code}, which is valid for two minutes. |
|timestamp 	|String|Yes|Timestamp|
|lang 	|String| is the language code, used in TXT, currently only supports English|

●Language code

| code 	| description |
|------ |------- |
| zh 	|中文|
| en 	|English|
|es| 	Spanish|

Special Note 1:
Ciphertext transmission encryption rules:
pwd = MD5( spid + fixed string (00000000) + pwd (plain text) + timestamp), please enter the current sending time for timestamp, otherwise it may exceed the validity period and fail the verification.
#### 1.1.4 Return fields:

|Name 	|Type|Description|
| ------- | ------- |------- |
| spid | 	String|Sending account|
|status 	|String|Submission status (refer to the submission status error code comparison table)|
| tcode 	|String|Template code|

#### 1.1.5 Return example:
```
{
" spid ": "XXX",
" tcode ": "code10000152",
"status": "0"
}
```

●Base64 encoding conversion sample code (file content converted to base64 encoding)
```
package com;
import cn.hutool .core.codec.Base64;
import java.io.File ;
import java.io.FileInputStream ;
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
                    fin.close ();
} catch ( IOException e) {
                    e.printStackTrace ();
}
}
}
return base64;
}
}
```

### 1.2 Voice template query

#### 1.2.1 Interface address:
http://ip:port/voice/template/state/v3
#### 1.2.2 Request example:
POST request JSON format
```
{
" spid ":"XXX",
" pwd ":"XXX",
"tcode":"code10000152",
"timestamp":"1658199144"
}
```
#### 1.2.3 Request parameters:
| Name| Type| Required| Description|
| -| ---- |--- |----- |
| spid 	|String|Yes|Sending account
| pwd 	|String|Yes|Password
| tcode 	|String|Yes|Template code
|timestamp| 	String|Yes|Timestamp

#### 1.2.4 Return fields:
|Name 	|Type|Description|
| ------- | ------- |------- |
| spid | 	String|Sending account
|status 	|String|Submission status (refer to the submission status error code comparison table)
|desc 	|String|Status description
| auditstatus | 	String | Audit status 1- Audit passed 2- Audit failed 3- Auditing 4- Disabled
| tcode | 	String|Template code
lang 	|String|language code

#### 1.2.5 Return example:
```
{
" spid ": "XXX",
" tcode ": "code10000152",
"auditstatus":"3",
"lang": " en ",
"status": "0"
}
```

### 1.3 Voice call
#### 1.3.1 Interface address:
http://ip:port/voice/call/v3
#### 1.3.2 Request example:
POST request JSON format
```
{
" spid ":"XXX",
" pwd ":"XXX",
"extnumber":"0062862565866",
"disnumber":"0062862565865",
"phone":"0062862565866",
"tcode":"code10000152",
"sid":"123",
"timestamp":"1658199144"
}
```
#### 1.3.3 Request parameters:
| Name| Type| Required| Description|
| -| ---- |--- |----- |
spid 	|String|Yes|Sending account
pwd 	|String|Yes|Password
extnumber|String 	|Yes|Seat number
disnumber|String 	|Yes|Caller
phone |String 	|Yes|Called
timestamp | 	String | yes | timestamp
sid 	|String|No|Custom serial number (1-24 digits + letters)

#### 1.3.4 Return fields:
|Name 	|Type|Description|
| ------- | ------- |------- |
spid 	|String|sending account
status 	|String|Submission status (refer to the submission status error code comparison table)
desc 	|String|Status description
sid 	|String|Custom serial number
phone|String 	|Customer number



#### 1.3.5 Return example:
```
{
"phone": "0062862565866"
" sid ": "123",
" spid ": "XXX",
"desc": "Sent successfully",
"status": "0"
}
```
### 1.4 Voice Initiation and Hang-up
#### 1.4.1 Interface address:
http://ip:port/voice/hangup/v3
#### 1.4.2 Request example:
POST request JSON format
```
{
" spid ":"XXX",
" pwd ":"XXX",
"extnumber":"0062862565866",
"phone":"006210000152",
"timestamp":"1658199144"
}
```
#### 1.4.3 Request parameters:
| Name| Type| Required| Description|
| -| ---- |--- |----- |
spid 	|String|Yes|Sending account
pwd 	|String|Yes|Password
extnumber | 	String | yes | seat number
phone|String 	|Yes|Customer number
timestamp | 	String | yes | timestamp


#### 1.4.4 Return fields:
|Name 	|Type|Description|
| ------- | ------- |------- |
spid 	|String|sending account
status 	|String|Submission status (refer to the submission status error code comparison table)
desc 	|String|Status description


#### 1.4.5 Return example:
```
{
" sid ": "123",
" spid ": "XXX",
"desc": "Hang up successfully",
"status": "0"
}
```

### 1.5 Voice notification template sending
#### 1.5.1 Interface address:
http://ip:port/voice/sendnotice/v3
#### 1.5.2 Request example:
POST request JSON format
```
{
" spid ":"XXX",
" pwd ":"XXX",
"phones":"0062862565898,0062862565866",
"tcode":"code10000152",
"sid":"123",
"timestamp":"1658199144"
}
```
#### 1.5.3 Request parameters:
| Name| Type| Required| Description|
| -| ---- |--- |----- |
spid 	|String|Yes|Sending account
pwd 	|String|Yes|Password
phones| 	String| yes| SMS receiving numbers, up to 1000, separated by commas
tcode 	|String|Yes|Template code
timestamp | 	String | yes | timestamp
sid 	|String|No|Custom serial number (1-24 digits + letters)

#### 1.5.4 Return fields:
|Name 	|Type|Description|
| ------- | ------- |------- |
spid 	|String|sending account
status 	|String|Submission status (refer to the submission status error code comparison table)
desc 	|String|Status description
sid 	|String|Custom serial number
results 	|String|Returns the serial number and number comparison set

results

|Name 	|Type|Description|
| ------- | ------- |------- |
phone 	|String|Mobile phone number
callid 	|String|serial number

#### 1.5.5 Return example:
```
{
"results": [
{
" callid ": "5180132024926408402",
"phone": "0062862565898"
},
{
" callid ": "5180132024926408403",
"phone": "0062862565866"
}
],
" sid ": "123",
" spid ": "XXX",
"desc": "Sent successfully",
"status": "0"
}
```
### 1.6 Voice notification file sending
#### 1.6.1 Interface address:
http://ip:port/voice/sendfile/v3
#### 1.6.2 Request example:
POST request JSON format
```
{
" spid ":"XXX",
" pwd ":"XXX",
"phone":"0062862565898",
" url ":"http://127.0.0.1:8888/abc.wav",
"sid":"123",
"timestamp":"1658199144"
}
```
#### 1.6.3 Request parameters:
| Name| Type| Required| Description|
| -| ---- |--- |----- |
spid 	|String|Yes|Sending account
pwd 	|String|Yes|Password
phone |String 	|Yes|Customer number
url|String 	|Yes|URL of the audio file
timestamp | 	String | yes | timestamp
sid 	|String|No|Custom serial number (1-24 digits + letters)

#### 1.6.4 Return fields:
|Name 	|Type|Description|
| ------- | ------- |------- |
spid 	|String|sending account
status 	|String|Submission status (refer to the submission status error code comparison table)
desc 	|String|Status description
sid 	|String|Custom serial number
phone|String 	|Customer number



#### 1.6.5 Return example:
```
{
"phone": "0062862565866"
" sid ": "123",
" spid ": "XXX",
"desc": "Sent successfully",
"status": "0"
}
```
### 1.7 Voice verification code template sending
#### 1.7.1 Interface address:
http://ip:port/voice/sendotp/v3
#### 1.7.2 Request example:
POST request JSON format
```
{
" spid ":"XXX",
" pwd ":"XXX",
"phone":"0062862565898",
"tcode":"code10000152",
"vcode":"123456",
"sid":"123",
"timestamp":"1658199144"
}
```
#### 1.7.3 Request parameters:
| Name| Type| Required| Description|
| -| ---- |--- |----- |
spid 	|String|Yes|Sending account
pwd 	|String|Yes|Password
phone 	|String|Yes|SMS receiving number, single number
tcode 	|String|Yes|Template code (must match the template code, and the template must be of TXT type)
vcode 	|String|Yes|4-8 digits, 124564
timestamp 	|String|Yes|Timestamp
sid 	|String|No|Custom serial number (1-24 digits + letters)

#### 1.7.4 Return fields:
|Name 	|Type|Description|
| ------- | ------- |------- |
spid 	|String|sending account
status 	|String|Submission status (refer to the submission status error code comparison table)
desc 	|String|Status description
sid 	|String|Custom serial number
results 	|String|Returns the serial number and number comparison set

results

|Name 	|Type|Description|
| ------- | ------- |------- |
phone 	|String|Mobile phone number
callid 	|String|serial number

#### 1.7.5 Return example:
```
{
"results": [
{
" callid ": "5180132024926408402",
"phone": "0062862565898"
},
{
" callid ": "5180132024926408403",
"phone": "0062862565866"
}
],
" sid ": "123",
" spid ": "XXX",
"desc": "Sent successfully",
"status": "0"
}
```
### 1.8 Voice parameter template sending
#### 1.8.1 Interface address:
http://ip:port/voice/senddyn/v3
#### 1.8.2 Request example:
POST request JSON format
```
{
" spid ":"XXX",
" pwd ":"XXX",
"phone":"0062862565898",
"tcode":"code10000152",
" tpram ":{ "name":"yintong","age":"18"},
"sid":"123",
"timestamp":"1658199144"
}
```
#### 1.8.3 Request parameters:
| Name| Type| Required| Description|
| -| ---- |--- |----- |
spid 	|String|Yes|Sending account
pwd 	|String|Yes|Password
phone 	|String|Yes|SMS receiving number, single number
tcode 	|String|Yes|Template code (must match the template code, and the template must be of TXT type)
tpram 	| map | no | variable { "key1": " value1 " , "key2": " value2"}}
timestamp 	|String|Yes|Timestamp
sid 	|String|No|Custom serial number (1-24 digits + letters)

#### 1.8.4 Return fields:
|Name 	|Type|Description|
| ------- | ------- |------- |
spid 	|String|sending account
status 	|String|Submission status (refer to the submission status error code comparison table)
desc 	|String|Status description
sid 	|String|Custom serial number
results 	|String|Returns the serial number and number comparison set

results

|Name 	|Type|Description|
| ------- | ------- |------- |
phone 	|String|Mobile phone number
callid |String 	|serial number

#### 1.8.5 Return example:
```
{
"results": [
{
" callid ": "5180132024926408402",
"phone": "0062862565898"
},
{
" callid ": "5180132024926408403",
"phone": "0062862565866"
}
],
" sid ": "123",
" spid ": "XXX",
"desc": "Sent successfully",
"status": "0"
}
```

### 1.9 Receipt address configuration
#### 1.9.1 Interface address:
http://ip:port/voice/callback/v3
#### 1.9.2 Request example:
POST request JSON format
```
{
" spid ":"XXX",
" pwd ":"XXX",
" voicecallback ":"http://ip:port/voice/callback",
"timestamp":"0901203005"
}
```
#### 1.9.3 Request parameters:
| Name| Type| Required| Description|
| -| ---- |--- |----- |
spid 	|String|Yes|Sending account
pwd 	|String|Yes|Password
voicecallback 	|String|Yes|receipt address
timestamp | 	String | yes | timestamp

#### 1.9.4 Return fields:
|Name 	|Type|Description|
| ------- | ------- |------- |
spid 	|String|sending account
status 	|String|Submission status

#### 1.9.5 Return example:
```
{
" spid ":"XXX",
"status":"0",
}

```


### 1.10 Voice message push
#### 1.10.1 Interface address:
http://ip:port/voice/callback (Please provide it on the receiving end, it can be modified by the interface or manually configured)
#### 1.10.2 Request example:
POST request JSON format
```
{
" spid ": "XXX",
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
    "customuuid":"0"
}
```

#### 1.10.3 请求参数：

| Name| Type| Required| Description|
| -| ---- |--- |----- |
| spid|String 	|Yes|Sending account
| extnumber|String 	|Yes|Seat number
| disnumber|String 	|Yes|Caller number
| callnumber|String 	|Yes|called number
| starttime|String | 	Yes|Call time
| answertime|String 	|No|Answer time
| endtime|String | 	No|Hang up time
| duration|String | 	No|Connection waiting time
| billsec|String | 	No|Call duration
| recordfile|String | 	No|Recording file name
| serverip|String | 	No|system ip
| context|String | 	No|Call direction callin incoming callout outgoing
| method|String | 	No|Dial method 2 Manual dial 3 Interface dial
| uuid | String | 	No | Call uuid
| customuuid|String | 	No|Customer customized parameters

### 1.11 Voice Balance Query
#### 1.11.1 Interface address:
http://ip:port/voice/balance/v3
#### 1.11.2 Request example:
POST request JSON format
```
{
" spid ":"XXX",
" pwd ":"XXX",
"timestamp":"0901203005"
}
```
#### 1.11.3 Request parameters:
| Name| Type| Required| Description|
| -| ---- |--- |----- |
| spid 	|String|Yes|Sending account|
| pwd 	|String|Yes|Password|
|timestamp 	|String|Yes|Timestamp|

#### 1.11.4 Return fields:
|Name 	|Type|Description|
| ------- | ------- |------- |
| spid | 	String|Sending account|
|status 	|String|Submission status|
|balance| 	String|Balance (seconds)|

#### 1.11.5 Return example:

```
{
" spid ":"XXX",
"status":"0",
"balance":"9999"
}
```
