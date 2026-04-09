## RCS Interface Description

### 1.1 RCS Sending

#### 1.1.1 Interface Address:

http://ip:port/rcs/send/v3

#### 1.1.2 Request Example:

POST Request JSON Format

```

{
"spid": "XXX",

"pwd": "XXX",

"timestamp": "1658199144",

"tcode":"rcs001",

"senderid": "1069111",

"phones": "0062862565898,0062862565866",

"sid": "123",

"fback":"rcs back SMS successful."

"cardheader": {

"title": "hello",

"description": "",

"imageurl":"https://sss.com/1.jpg",

"urlThumbnail": "", "link": { 
"text": "Pidela aqui", 
"texturl": "https://wellxb.com/ig022" 
} 
"horizontal": false 
} 
"cardbody": { 
"cards": [ 
{ 
"title": "Carousel Test 1", 
"description": "This a carousel", 
"urlImage": "https://rcs.com.mx/upload/2603101-banner1.png", 
"urlThumbnail": "", 
"call": { 
"text": "Test", 
"number": "+625549087116" 
} 
}, 
{ 
"title": "Carousel Test 2", 
"description": "This is a carousel2", 
"urlImage": "https://rcs.com.mx/upload/26031-banner2.png", 
"urlThumbnail": "", 
"link": { "text": "Test",

"url": ""

}
}
]

}
}

```

#### 1.1.3 Request Parameters:

| Name|Type| Required|Description |

| -| ---- |--- |----- |

|spid|String |Yes |Sender Account|

|pwd |String |Yes |Password, see Special Note 1|

|timestamp |String |Yes |Timestamp|

|tcode|String |Yes |Template Encoding|

|phones|String|Yes |Receiving Numbers, maximum 1000, separated by commas|

|senderid|String |Yes |senderid|

|cardheader|JSON |Yes |cardheader message content|

|cardbody|JOSN|No |cardbody message content|

|fback|String |Yes | RCS messages are not supported, will be converted to SMS content (UTF-8 encoded and then converted to hexadecimal). For example: Hello world, after encoding becomes 48656C6C6F20776F726C64|

|sid|String |No| Custom serial number (1-24 digits + letters)|

cardheader

| Name| Type| Required| Description |

| -| ---- |--- |----- |

|title|String |Yes | Title|

|description|String |Yes | Description|

|urlImage|String|Yes | Image path, maximum size. 1440px x 720px|

|urlThumbnail|String |Yes | Thumbnail path|

|link|String |Yes | Button component|

|horizontal|String |Yes | Horizontal|

cardbody

| Name| Type| Required| Description |

| -| ---- |--- |----- |

|title|String |Yes | Title|

|description|String |Yes | Description|

|urlImage|String|Yes | Image path, maximum size 960px x 720px |

|urlThumbnail|String |Yes | Thumbnail path |

|call|String |Yes | Telephone component |

link

| Name| Type| Required| Description |

| -| ---- |--- |----- |

|text|String |Yes | Title |

|url|String |Yes | Jump link |

call

| Name| Type| Required| Description |

| -| ---- |--- |----- |

|text|String |Yes | Title |

|number|String |Yes | Number |

Special Note 1: Encryption rules for encrypted transmission:

pwd = MD5(spid + fixed string (00000000) + pwd(plaintext) + timestamp), please pass the current sending time as the timestamp, otherwise it may expire and fail verification.

#### 1.1.4 Returned Fields:

| Name | Type | Description |

| ------- | ------- |------- |

| spid | String | Sending Account |

| status | String | Submission Status (Refer to Submission Status Error Code Table) |

| sid | String | Custom Serial Number |

| desc | String | Description |

| results | String | Returns a set of serial numbers and phone numbers |

#### 1.1.5 Return Example:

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

"desc": "Sent successfully",

"status": "0"

}
```
### 1.2 Receipt Push

> #### 1.2.1 Interface Address:

http://ip:port/rcs/rptrecevie (Please provide this to the recipient)

> #### 1.2.2 Request Example:

POST Request JSON Format

```
{
"spid": "XXX",

"total": "2",

"rpts": [{

"errcode": "DELIVRD",

"msgid": "XXX",

"phone": "0062862565898",

"sid": "123"

}, {

"errcode": "DELIVRD",

"msgid": "XXX",

"phone": "0062862565899",

"sid": "123" }]
}
```

> #### 1.2.3 Request Parameters:

| Name | Type | Required | Description |

|---|---|---|---|

|spid| String |Yes| Sending Account|

|total| String |Yes | Total Number of Items|

|rpts |JSON|Yes| Status Details|

rpts

|Name | Type | Required | Description|

|---|---|---|---|---|

|msgid |String |Yes | Return Serial Number|

|phone |String |Yes | Mobile Number|

|sid |String |No | Custom Serial Number|

|errcode| String |Yes | Receipt Error Code (Refer to the Receipt Report Error Code Reference Table)|

### 1.3 Uplink Push

> #### 1.3.1 Interface Address:

http://ip:port/rcs/morecevie (Please provide this to the recipient)

> #### 1.3.2 Request Example:

POST Request JSON Format

```

{
"spid": "XXX",

"total": "2",

"mos": [{

"senderid": "85033",

"message": "OK",

"phone": "0062862565898",

"msgid":"432123432523412"

}, {

"senderid": "850331",

"message": "THANK YOU",

"phone": "0062862565899",

"msgid":"432123432523412"

}]

}
```

> #### 1.2.3 Request Parameters:

| Name | Type | Required | Description |

|---|---|---|---|

|spid| String |Yes| Sending Account|

|total| String| Yes | Total Number of Items|

|mos |JSON|Yes| Status Details|

mos

|Name |Type |Required | Description|

|---|---|---|---|---|

|msgid |String| No | Returns Serial Number|

|phone |String| Yes | Mobile Number|

|senderid |String| Yes | Senderid|

|message| String| Yes | Previous Message Content|

### 1.4 Error Code Table

> #### 1.4.1 Submission Status Error Code Reference Table

|Error Status | Error Description|

|---|---|

|0/ACCEPTD | Submission Successful|

|-1 | Incorrect Account or Password|

|-2 | Illegal Number Found |

-3 | Billing Failed |

-4 | Number Not Found |

-5 | Content Not Found |

-6 | Signature Not Reported |

-7 | Channel Allocation Error |

-8 | Insufficient Balance |

-9 | Duplicate Number |

-10 | Number Not Found |

-11 | Limited Sending Times |

-12 | Illegal Request IP |

-13 | Command Error |

-14 | Custom Serial Number Error (1-24 digits + letters) |

-15 | Time Range Error |

-16 | Encryption Password Error |

-100 | Unknown Error |

> #### 1.4.2 Receipt Report Error Code Reference Table

| Error Status | Error Description |

|---|---|

| 0/DELIVRD | Sent to Mobile Phone |

| EXPIRED | Message Expired |

| DELETED | Message Deleted |

| UNDELIV |Unable to deliver|

|UNKNOWN |Status unknown|

|REJECTD |SMS rejected|

|ACCEPTD |API message received|

|REJECTD |API message rejected|

```