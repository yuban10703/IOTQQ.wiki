## API的使用简介

api不能频繁访问(大于一秒一次),不然会返回错误...

大部分API请求方式都是POST

以下所有演示都以本机IP+默认端口演示

------

**关于请求信息中的sendToType:**

**为1时为好友会话,这时的toUser为对方的QQ号,groupid保持0就行**

**为2时是群聊,这时的toUser为群号,groupid填不填貌似都可以**

**为3时是临时会话,这时的toUser为对方的QQ号,groupid为发起临时会话的群号**

------

**关于webAPI的返回:**

**一般返回Ret:0是成功,其他的返回都可能出问题了,但消息可能也可以发出去,如果请求太快会返回错误(会把你的请求返回回来)**

<img src="https://cdn.jsdelivr.net/gh/yuban10703/BlogImgdata/img/20200626155934.png" alt="image-20200626155934929" style="zoom: 67%;" />

------

### API调试

可以用浏览器插件[Talend API Tester - Free Edition](https://chrome.google.com/webstore/detail/talend-api-tester-free-ed/aejoelaoggembcahagimdiliamlcdmfm)

然后导入仓库中的[**ENV.json**](https://github.com/IOTQQ/IOTQQ/blob/master/ENV.json)和[**WebAPI.json**](https://github.com/IOTQQ/IOTQQ/blob/master/WebAPi.json) 

详细操作:

![image-20200626153944143](https://cdn.jsdelivr.net/gh/yuban10703/BlogImgdata/img/20200626153944.png)

![image-20200626154059182](https://cdn.jsdelivr.net/gh/yuban10703/BlogImgdata/img/20200626154059.png)

![image-20200626154156616](https://cdn.jsdelivr.net/gh/yuban10703/BlogImgdata/img/20200626154156.png)

![image-20200626154219005](https://cdn.jsdelivr.net/gh/yuban10703/BlogImgdata/img/20200626154219.png)

![image-20200626154235982](https://cdn.jsdelivr.net/gh/yuban10703/BlogImgdata/img/20200626154236.png)

![image-20200626154336982](https://cdn.jsdelivr.net/gh/yuban10703/BlogImgdata/img/20200626154337.png)

![image-20200626154409462](https://cdn.jsdelivr.net/gh/yuban10703/BlogImgdata/img/20200626154409.png)

![image-20200626154445492](https://cdn.jsdelivr.net/gh/yuban10703/BlogImgdata/img/20200626154445.png)

![image-20200626154546711](https://cdn.jsdelivr.net/gh/yuban10703/BlogImgdata/img/20200626154546.png)

![image-20200626155044505](https://cdn.jsdelivr.net/gh/yuban10703/BlogImgdata/img/20200626155044.png)



------

### 发送文字消息

URL:  http://127.0.0.1:8888/v1/LuaApiCaller

##### 请求信息:

params:

```
{
'qq': 123456789,  #bot的QQ
'funcname': 'SendMsg'
}
```

json:

```
{
  "toUser":987654321,  #发到哪个QQ或者群号
  "sendToType":1,   #自己选择对应会话的数值
  "sendMsgType":"TextMsg",
  "content":"文字消息",   #要发送的文字内容
  "groupid":0,  #群号
  "atUser":0  #要@的QQ号
}
```

**好友:**

![image-20200626165013474](https://cdn.jsdelivr.net/gh/yuban10703/BlogImgdata/img/20200626165013.png)

**群聊:**

![image-20200626165713490](https://cdn.jsdelivr.net/gh/yuban10703/BlogImgdata/img/20200626165713.png)

**临时会话:**

![image-20200626171159450](https://cdn.jsdelivr.net/gh/yuban10703/BlogImgdata/img/20200626171159.png)

------

### 发送图片消息

URL:  http://127.0.0.1:8888/v1/LuaApiCaller

##### 请求信息:

params:

```
{
'qq': 123456789,  #bot的QQ
'funcname': 'SendMsg'
}
```

json:

```
{
  "toUser":987654321, #发到哪个QQ或者群号
  "sendToType":1,  #自己选择对应会话的数值
  "sendMsgType":"PicMsg",
  "content":"test",   #文字消息
  "groupid":0,  #群号
  "atUser":0,  
  "picUrl":"",  #图片的url,iotqq会自动加Referer
  "picBase64Buf":"",  #base64后的图片
  "fileMd5":"",  #图片MD5,不建议使用,MD5会过期
  "flashPic":true #闪照:仅群聊可用
}
```

**好友:**

![image-20200626165319585](https://cdn.jsdelivr.net/gh/yuban10703/BlogImgdata/img/20200626165319.png)

**群聊:**

![image-20200626165446969](https://cdn.jsdelivr.net/gh/yuban10703/BlogImgdata/img/20200626165447.png)

**临时会话:**

![image-20200626171322291](https://cdn.jsdelivr.net/gh/yuban10703/BlogImgdata/img/20200626171322.png)

**ps:**

**picUrl 和picBase64Buf 二选一 优先处理fileMd5字段**

------

### 发送语音消息

待补充

------

### 发送大表情

待补充

------

### 回复消息

待补充

------

### 撤回消息

待补充

------

### 设置群公告

待补充

------

### 设置禁言

待补充

------

### 待补充

......