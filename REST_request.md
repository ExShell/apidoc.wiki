**# API调用请求说明# **

* POST请求头信息中必须声明 Content-Type:application/json;GET请求头信息中必须声明 Content-Type:application/x-www-form-urlencoded。(中文用户建议设置 Accept-Language:zh-cn)。
* 所有调用需要按照API的说明进行参数封装，并以GET或者POST的方式提交。
* 所有请求必须使用https。
* 服务端处理请求并以json的格式返回结果。
* 查询资产时先查询用户的所有账号，然后对指定的账户查询具体余额。
* 建议所有的API调用都进行签名，否则可能会受到限流约束。