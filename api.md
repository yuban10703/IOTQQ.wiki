## API的使用简介

api不能频繁访问(大于一秒一次),不然会返回错误...

大部分API请求方式都是POST

以下所有演示都以本机IP+默认端口演示



> 关于请求信息中的sendToType:

> 为1时为好友会话,这时的toUser为对方的QQ号,groupid保持0就行
>
> 为2时是群聊,这时的toUser为群号,groupid填不填貌似都可以
>
> 为3时是临时会话,这时的toUser为对方的QQ号,groupid为发起临时会话的群号

------

### API调试

可以用浏览器插件[Talend API Tester - Free Edition](https://chrome.google.com/webstore/detail/talend-api-tester-free-ed/aejoelaoggembcahagimdiliamlcdmfm)

然后导入仓库中的[**WebAPI.json**](https://github.com/IOTQQ/IOTQQ/blob/master/WebAPi.json) 

详细操作:

待补充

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
  "fileMd5":""  #图片MD5,不建议使用,MD5会过期
}
```

ps:

picUrl,picBase64Buf,fileMd5,三选一,不能同时发

------

