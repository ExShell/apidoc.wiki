# RESTful API 使用指南

## RESTful API 简介

ExShell为程序交易用户提供了一套全新的API，可以使用户快速的接入ExShell主交易站点的交易系统。

| API功能 | 适用交易对 |  适用站点 | 访问URL |
| ------- | -------- | -------- | ------ |
| 交易及行情| 主站所有交易对 | ExShell主站 | [https://api.exshell.com/v1](https://api.exshell.com/v1)|


通过RESTful API用户可以实现以下功能:

* 用户资产信息查询。
* 下单，撤单及订单查询操作。
* 市场行情。包括K线，深度，实时成交，24小时聚合行情等。
* 充提币
* 杠杆交易(借贷)

## API调用请求说明

* POST请求头信息中必须声明 Content-Type:application/json;GET请求头信息中必须声明 Content-Type:application/x-www-form-urlencoded。(中文用户建议设置 Accept-Language:zh-cn)。
* 所有调用需要按照API的说明进行参数封装，并以GET或者POST的方式提交。
* 所有请求必须使用https。
* 服务端处理请求并以json的格式返回结果。
* 查询资产时先查询用户的所有账号，然后对指定的账户查询具体余额。
* 建议所有的API调用都进行签名，否则可能会受到限流约束。

## API签名运算
为了防止API请求在Internet传输的时候被篡改，我们要求用户在每个API请求中带上签名，以此来校检请求是否被修改过。通常来说一个合法的请求由以下几个部分组成：

* 方法请求地址 即访问服务器地址加上方法名。如api.exshell.com/v1/priv/orders。
* API 访问密钥（AccessKeyId）即您申请的APIKEY中的AccessKey。
* 签名协议版本（SignatureVersion），我们使用2。
* 签名方法（SignatureMethod） 用户计算签名的基于哈希的协议，我们使用HmacSHA256。
* 时间戳（Timestamp） 您发出请求的时间 (UTC 时区) 。
* 参数，包括必选的和可选的参数。注意：对于GET请求，每个方法自带的参数都需要进行签名运算； 对于POST请求，每个方法自带的参数不进行签名认证，即POST请求中需要进行签名运算的只有AccessKeyId、SignatureMethod、SignatureVersion、Timestamp四个参数，其它参数放在body中。
* 签名计算得出的值，用于确保签名有效和未被篡改。

例如：

```
https://api.exshell.com/v1/priv/orders? 
AccessKeyId=e2******-99y*******-84******-7********
&SignatureVersion=2
&order-id=12347776655
&SignatureMethod=HmacSHA256
&Timestamp=2018-10-18T14%3A18%3A20
&Signature=calculated value
```
### 计算签名步骤：
下面以上述例子的订单查询接口为例来对签名步骤进行说明：
1. 请求方法（GET 或 POST），后面添加换行符\n。
```
GET\n
```
2. 添加小写的访问地址，后面添加换行符\n
```
api.exshell.com\n
```
3. 按照ASCII码的顺序对参数名进行排序(使用 UTF-8 编码，且进行了 URI 编码，十六进制字符必须大写，如‘:’会被编码为'%3A'，空格被编码为'%20')。 
例如，下面是请求参数的原始顺序：

```
AccessKeyId=e2******-99y*******-84******-7********
SignatureVersion=2
order-id=12347776655
SignatureMethod=HmacSHA256
Timestamp=2018-10-18T14%3A18%3A20
```
排序后变成：

```
AccessKeyId=e2******-99y*******-84******-7********
SignatureMethod=HmacSHA256
SignatureVersion=2
Timestamp=2018-10-18T14%3A18%3A20
order-id=12347776655
```
按照以上顺序将各个参数用‘&’字符连接起来。

```
AccessKeyId=e2******-99y*******-84******-7********&SignatureMethod=HmacSHA256&SignatureVersion=2&Timestamp=2018-10-18T14%3A18%3A20&order-id=12347776655
```
最终要签名的字符串如下：

```
GET\n
api.exshell.com\n
AccessKeyId=e2******-99y*******-84******-7********&SignatureMethod=HmacSHA256&SignatureVersion=2&Timestamp=2018-10-18T14%3A18%3A20&order-id=12347776655
```
使用上述最终的签名字符串和密钥（SecretKey）进行签名
```
ew******-c8*******-xs********jk********
```
对得到的签名进行Base64编码并作为Signature参数的值添加到API请求中。将此参数添加到请求时，必须将该值进行URI编码。
```
458FHGusllUDLlywqqTTAAAZXXXos-8ss9+sXUUOCJ97=
```
最后发送到服务端的请求如下：
```
https://api.exshell.com/v1/priv/orders?AccessKeyId=e2******-99y*******-84******-7********&SignatureMethod=HmacSHA256&SignatureVersion=2&Timestamp=2018-10-18T14%3A18%3A20&order-id=12347776655&Signature=458FHGusllUDLlywqqTTAAAZXXXos-8ss9+sXUUOCJ97=




## Getting Started

* [Getting Started with Kingfisher](https://github.com/onevcat/Kingfisher/wiki/Getting-Started-with-Kingfisher)
    * [Install Kingfisher](https://github.com/onevcat/Kingfisher/wiki/Installation-Guide)
    * [Cheat Sheet](https://github.com/onevcat/Kingfisher/wiki/Cheat-Sheet)
* [API Reference](http://onevcat.github.com/Kingfisher/)

## Migration Guide

* [3.0 Migration Guide](https://github.com/onevcat/Kingfisher/wiki/Kingfisher-3.0-Migration-Guide)
* [2.0 Migration Guide](https://github.com/onevcat/Kingfisher/wiki/Kingfisher-2.0-Migration-Guide)

## Communication

* [FAQ](https://github.com/onevcat/Kingfisher/wiki/FAQ)
* [Ask a question](http://stackoverflow.com/search?q=kingfisher)
* [Submit an issue](https://github.com/onevcat/Kingfisher/issues/new)
* [Open a pull request](https://github.com/onevcat/Kingfisher/compare)

## Information

* [Change Log](https://github.com/onevcat/Kingfisher/blob/master/CHANGELOG.md)

```


[Installation](https://github.com/onevcat/Kingfisher/wiki/Installation-Guide) - [Cheat Sheet](https://github.com/onevcat/Kingfisher/wiki/Cheat-Sheet) - [FAQ](https://github.com/onevcat/Kingfisher/wiki/FAQ) - [API Reference](http://onevcat.github.com/Kingfisher/)
