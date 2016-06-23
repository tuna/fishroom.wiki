# Changelog

- 2016.06.23 加入 `X-TOKEN-ID`, `X-TOKEN-KEY` header，发消息返回json
- 2016.06.14 首次更新


# 认证
每个请求中都应该带有 `X-TOKEN-ID` 和 `X-TOKEN-KEY` 两个 header

| Header | 说明 |
| -------| --- |
| X-TOKEN-ID | API token id |
| X-TOKEN-KEY | API token key |

# API list

## 监听消息流
```
GET https://fishroom.tuna.moe/api/messages
```
### URL 参数

| 参数 | 说明 |
| ---- | --- |
| room | 可选，监听的聊天室id |

### 测试
建议使用 [httpie](https://github.com/jkbrzt/httpie)
```
http GET https://fishroom.tuna.moe/api/messages id==<token_id> key==<token_key> room==tuna
```
```http
HTTP/1.1 200 OK
Connection: keep-alive
Content-Length: 289
Content-Type: application/json
Date: Tue, 14 Jun 2016 06:19:53 GMT
Etag: "c8f31750665e2314b9639e02c3c0ada33924dc6d"
Server: nginx/1.9.10
Strict-Transport-Security: max-age=31536000

{
    "messages": [
        {
            "botmsg": false,
            "channel": "telegram",
            "content": "excited",
            "date": "2016-06-14",
            "media_url": "",
            "mtype": "text",
            "opt": {
                "msg_id": 48853,
                "username": "gumblex"
            },
            "receiver": "-1001026262135",
            "rich_text": null,
            "room": "tuna",
            "sender": "gumblex",
            "time": "14:17:26"
        }
    ]
}
```

## 发送消息

```
POST https://fishroom.tuna.moe/api/messages/<roomid>/
```

### POST JSON

```js
{
    "sender": "nickname", // 可选，默认值为API应用名
    "content": "message content" // 消息内容
}
```

### 测试

```
http --json POST https://fishroom.tuna.moe/api/messages/tuna-random/ \
    id==<token_id> key==<token_key> sender=<sender> content=<content>
```

```http
HTTP/1.1 200 OK
Connection: keep-alive
Content-Length: 2
Content-Type: application/json
Date: Tue, 14 Jun 2016 06:26:44 GMT
Server: nginx/1.9.10
Strict-Transport-Security: max-age=31536000

{"message": "OK"}
```
