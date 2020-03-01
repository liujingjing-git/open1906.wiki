### 获取Access_Token 请求方式:GET
参数 | 值
-|-
app_id|appid (返回ID)
app_secret|appsecret (秘钥)

Response(返回值):
```
{
            'errot' => 0,   //错误码
            'access_token' => $access_token,  //access_token
            'expire' => 7200     //过期时间
}
```
