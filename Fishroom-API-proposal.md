# Changelog

- 2016.06.14 首次更新

# API list

## 监听消息流
```
GET https://fishroom.tuna.moe/api/messages
```
### URL 参数

| 参数 | 说明 |
| ---- | --- |
| id | API token id |
| key | API token key |
| room | 可选，监听的聊天室id |

## 发送消息

```
POST https://fishroom.tuna.moe/api/messages/<roomid>
```
### URL 参数

| 参数 | 说明 |
| ---- | --- |
| id | API token id |
| key | API token key |

### POST JSON

```js
{
    "sender": "nickname", // 可选，默认值为API应用名
    "content": "message content" // 消息内容
}
```

