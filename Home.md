# 1. 需求
- 用C实现一个简单的http服务器
- epoll多路复用
- 配置文件
- 正向代理、反向代理
- https

# 2. 概要
## 2.1 simple httpd
简单服务器的流程：
- 读request请求
- 解析请求中的路径
- 到对应路径读取磁盘文件

## 2.2 epoll多路复用
(TODO)
(参考UNIX网络编程)

## 2.3 配置文件
- 字符串的解析
- 配置参数（监听端口）

## 2.3 正向代理
修改请求并转发，以及到后台的多路复用

## 2.4 socket接口
(TODO)

# 3. 阅读任务
[tinyhttpd解析](https://github.com/EZLippi/Tinyhttpd)

[IO多路复用之epoll总结](https://www.cnblogs.com/Anker/archive/2013/08/17/3263780.html)

[rfc2616](https://tools.ietf.org/html/rfc2616) | [rfc7230](https://tools.ietf.org/html/rfc7230) | [rfc7231](https://tools.ietf.org/html/rfc7231) | [rfc7232](https://tools.ietf.org/html/rfc7232) | [rfc7233](https://tools.ietf.org/html/rfc7233) | [rfc7234](https://tools.ietf.org/html/rfc7234) | [rfc7235](https://tools.ietf.org/html/rfc7235)

[HTTP Made Really Easy](http://www.jmarshall.com/easy/http/)

[一个稍微复杂的web server](https://github.com/cesanta/mongoose)

[nweb(google pdf版)](https://drive.google.com/file/d/0B3msld7qnNOhN1NXaFIwSFU2Mjg/view) | [nweb github版](https://github.com/ankushagarwal/nweb)

# 4. 实验环境
Ubuntu 17.10 server 2

Ubuntu 17.10 server 3