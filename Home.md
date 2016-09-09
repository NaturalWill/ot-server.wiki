Welcome to the orgtree wiki!


## Common


* API BASE URL: 见 swagger 文档

* HTTP Header: `Accept: application/json`

* API 响应状态

根据 HTTP 状态码判断，如无特别说明， HTTP 状态码为 2XX 并且 Content-Type 为 application/json 时表示请求无误。
HTTP 状态码为 4xx 时表示请求失败，如无特别说明，失败后返回错误消息字符串或字符串数组。


## HTTP 状态码


#### 200

OK 请求已成功，请求所希望的响应头或数据体将随此响应返回。


    {
        "code": 0,
        "data": {
            "avatar_url": "http://localhost/uc/uc_server/images/noavatar_small.gif"
        },
        "msg": "进行的操作完成了",
        "action": "do_success"
    }

说明：

code 为错误代码， 0 表示请求成功, 1 表示请求失败。

msg 为可以呈现给用户的消息。

action 为错误类型。

data 为请求所希望的数据体。




#### 403

Forbidden 服务器已经理解请求，但是拒绝执行它。

原因：

没有相应的权限或数据有误。

    {
        "code": 1,
        "msg": "验证码错误"
    }

说明：

code 为错误代码， 1 表示请求失败。

msg 为可以呈现给用户的错误消息。


#### 422  

Unprocessable Entity 请求格式正确，但是由于含有语义错误，无法响应。

原因：

缺少必要参数，或参数格式有误，错误以 json 数据返回。 

    {
        "mobile": [
            "The mobile format is invalid.",
            "The mobile must be 11 digits."
        ],
        "system": [
            "The system field is required."
        ],
        "code": [
            "The code must be between 4 and 8 digits."
        ]
    }

说明：

键为参数名称，值为错误原因。


参考 [HTTP状态码](https://zh.wikipedia.org/wiki/HTTP状态码)