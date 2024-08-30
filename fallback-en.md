### 1. SMS backfill
> #### 1.1 Interface address:
http://ip:port/sms/fallback/v3
> #### 1.2 Request example:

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


> #### 1.3 Request parameters:

| Name| Type| Required| Description|
|---|---|---|---|
|spid | String | Yes | Sending account |
|pwd | String | Yes | Password |
|timestamp | String | yes | timestamp |
|msgid | String | Yes | Send the returned sequence of submission |
|phone | String | No | Number (one of the two must be filled in) |


Special Note 1:
Ciphertext transmission encryption rules:
pwd = MD5(spid + fixed string (00000000) + pwd(plain text) + timestamp), please enter the current sending time for timestamp, otherwise it may exceed the validity period and the verification will fail.
> #### 1.4 Return fields:

|Name| 	Type|Description|
|---|---|---|
|spid 	|String|Sending account|
|status 	|String|Submission status (refer to the submission status error code comparison table)|

> #### 1.5 Return example:

```
{
    "spid": "XXX",
    "status": "0"
}
   
```
