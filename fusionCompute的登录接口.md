# 官方文档是错的！
# 官方文档是错的！
# 官方文档是错的！

参考的是官网的这份API文档，[这里](https://support.huawei.com/enterprise/en/doc/EDOC1000171191?idPath=22658044%7C7919788%7C9856606%7C21462752%7C8576912)，(需要登录华为账号才能下载)。

文档里面是这样写的：
```
无请求正文。请求消息头中可携带如下头域：
Accept-Language语言类型。可选，默认中文。
X-Auth-User 用户名。必选。
X-Auth-Key 用户密码，密码传递方式根据X-ENCRIPT-ALGORITHM决定，默认使用SHA-256加密后传递。必选。
X-Auth-UserType用户类型（服务器整合场景使用），可选，默认对接账户。取值范围：
“0”：本地帐户
“1”：域账户
“2”：对接账户
X-Auth-AuthType 认证类型，可选，默认本地认证。取值范围：
“0”：本地认证
“1”：级联域认证
X-ENCRIPT-ALGORITHM 用户密码加密方式，可选，默认为SHA-256加密。
“0”： 用户密码使用SHA-256加密。
“1”： 用户密码为明文。
```
<br>

根据实测，如下3个字段为必填。
将如下字典作为requests.post()的参数传入即可登录，即requests.post(url, headers=headersFC)即可获得登录token。
```
headersFC = {
        'X-Auth-User': 'user',
        'X-Auth-Key': 'password',
        'X-Auth-UserType': '0',
    }

password = urllib.sha256(password.encode()).hexdigest();
```
## 注意，密码必须强制使用sha256加密，即使显式设为使用明文也不行！
## 注意，密码必须强制使用sha256加密，即使显式设为使用明文也不行！
## 注意，密码必须强制使用sha256加密，即使显式设为使用明文也不行！

# fusionCompute VRM控制台API的端口是7443，不是网页登录的8443！！！
# fusionCompute VRM控制台API的端口是7443，不是网页登录的8443！！！
# fusionCompute VRM控制台API的端口是7443，不是网页登录的8443！！！