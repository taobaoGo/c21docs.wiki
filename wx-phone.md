# 微信授权手机号登录

## 获取openid和session-key
```shell
## /api/v1/weixin/sns/jscode2session
curl -X GET "https://uctest.c21sis.com:40002/api/v1/weixin/sns/jscode2session?code=%2Fapi%2Fv1%2Fweixin%2Fsns%2Fjscode2session" -H "accept: application/json"
```
Response JSON
```json
{
  "code": 200,
  "message": "succession",
  "data": {
    "openid": "ob25c5ZfDjrKBsIzLtQwQw5FYTxU",
    "session_key": "lB9BjgJ1RVEMh9Rd/EjU9Q==",
    "unionid": "",
    "errcode": 0,
    "errmsg": ""
  }
}
```

## 手机登录[注册并登录]
/api/v1/weixin/sns/phonelogin  
- Post JSON
```json
{
  "openid": "ob25c5ZfDjrKBsIzLtQwQw5FYTxU",
  "phone": {
    "encryptedDate": "MFEsnpGqhT9QwlXzIbIsLoWn35FentvhOxSvVxDLxYX1aW9hfBoRSvHB/JRVcpXmGVQsJL5LTakQEQwAaBrnI7XRvNHtIKgs6CxNvgB/3hor5lGMqzX5tJkCtDVboBXtj6glavYlseS9Z99Sm/OtEpjop3VWLx/WS9ZinUhSd1MvyBAY8E7tdNaQ5kGrITPubEUHQvCbC3fQORbHHJvXsg==",
    "iv": "8W48mq0ZZsRyditoAiR/wA==",
    "sessionKey": "lB9BjgJ1RVEMh9Rd/EjU9Q=="
  },
  "reg_city_name": "北京",
  "reg_region_code": "B025",
  "reg_source_id": 3,
  "reg_source_name": "小程序"
}
```
```shell
curl -X POST "https://uctest.c21sis.com:40002/api/v1/weixin/sns/phonelogin" -H "accept: application/json" -H "Content-Type: application/json" -d "{ \"openid\": \"ob25c5ZfDjrKBsIzLtQwQw5FYTxU\", \"phone\": { \"encryptedDate\": \"MFEsnpGqhT9QwlXzIbIsLoWn35FentvhOxSvVxDLxYX1aW9hfBoRSvHB/JRVcpXmGVQsJL5LTakQEQwAaBrnI7XRvNHtIKgs6CxNvgB/3hor5lGMqzX5tJkCtDVboBXtj6glavYlseS9Z99Sm/OtEpjop3VWLx/WS9ZinUhSd1MvyBAY8E7tdNaQ5kGrITPubEUHQvCbC3fQORbHHJvXsg==\", \"iv\": \"8W48mq0ZZsRyditoAiR/wA==\", \"sessionKey\": \"lB9BjgJ1RVEMh9Rd/EjU9Q==\" }, \"reg_city_name\": \"北京\", \"reg_region_code\": \"B025\", \"reg_source_id\": 3, \"reg_source_name\": \"小程序\"}"
```
- Response JOSN
```json
{
  "code": 200,
  "message": "succession",
  "data": {
    "User": {
      "UserID": 733,
      "UserName": "",
      "Phone": "15201572269",
      "Is30Days": true,
      "SourceID": 3,
      "Expire": 1587374386,
      "HasPassword": true
    },
    "Token": "3733333a333a3334373732383162323939363266363634373366323631386336336230616161"
  }
}
```
