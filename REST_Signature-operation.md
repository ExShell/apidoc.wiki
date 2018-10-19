# API签名
## API签名运算
为了防止API请求在Internet传输的时候被篡改，我们要求用户在每个API请求中带上签名，以此来校检请求是否被修改过。通常来说一个合法的请求由以下几个部分组成：

* 方法请求地址 即访问服务器地址加上方法名。如api.exshell.io/v1/priv/orders。
* API 访问密钥（AccessKeyId）即您申请的APIKEY中的AccessKey。
* 签名协议版本（SignatureVersion），我们使用2。
* 签名方法（SignatureMethod） 用户计算签名的基于哈希的协议，我们使用HmacSHA256。
* 时间戳（Timestamp） 您发出请求的时间 (UTC 时区) 。
* 参数，包括必选的和可选的参数。注意：对于GET请求，每个方法自带的参数都需要进行签名运算； 对于POST请求，每个方法自带的参数不进行签名认证，即POST请求中需要进行签名运算的只有AccessKeyId、SignatureMethod、SignatureVersion、Timestamp四个参数，其它参数放在body中。
* 签名计算得出的值，用于确保签名有效和未被篡改。

例如：

```
https://api.exshell.io/v1/priv/orders? 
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
api.exshell.io\n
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
api.exshell.io\n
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
https://api.exshell.io/v1/priv/orders?AccessKeyId=e2******-99y*******-84******-7********&SignatureMethod=HmacSHA256&SignatureVersion=2&Timestamp=2018-10-18T14%3A18%3A20&order-id=12347776655&Signature=458FHGusllUDLlywqqTTAAAZXXXos-8ss9+sXUUOCJ97=