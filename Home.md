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

[epoll详解](http://blog.csdn.net/xiajun07061225/article/details/9250579)

[rfc2616](https://tools.ietf.org/html/rfc2616) | [rfc7230](https://tools.ietf.org/html/rfc7230) | [rfc7231](https://tools.ietf.org/html/rfc7231) | [rfc7232](https://tools.ietf.org/html/rfc7232) | [rfc7233](https://tools.ietf.org/html/rfc7233) | [rfc7234](https://tools.ietf.org/html/rfc7234) | [rfc7235](https://tools.ietf.org/html/rfc7235)

[HTTP Made Really Easy](http://www.jmarshall.com/easy/http/)

[一个稍微复杂的web server](https://github.com/cesanta/mongoose)

[nweb(google pdf版)](https://drive.google.com/file/d/0B3msld7qnNOhN1NXaFIwSFU2Mjg/view) | [nweb github版](https://github.com/ankushagarwal/nweb)

[Beej's Guide to Network Programming 简体中文版](http://beej-zhcn.netdpi.net/)
# 4. 实验环境
Ubuntu 17.10 server 2

Ubuntu 17.10 server 3

# 5. 设计
服务端监听

startup
  socket
  setsockopt
  bind
  getsockname
  listen
accept
accept_request

```
httpd = socket(PF_INET, SOCK_STREAM, 0);
```

# 6. socket编程
## socket
```
#include <sys/types.h>
#include <sys/socket.h>
int socket(int domain, int type, int protocol);
domain:
    Name                 Purpose                          Man page
    PF_UNIX, PF_LOCAL    Local communication              unix(7)
    PF_INET              IPv4 Internet protocols          ip(7)
    PF_INET6             IPv6 Internet protocols
    PF_IPX               IPX - Novell protocols
    PF_NETLINK           Kernel user interface device      netlink(7)
    PF_X25               ITU-T X.25 / ISO-8208 protocol    x25(7)
    PF_AX25              Amateur radio AX.25 protocol
    PF_ATMPVC            Access to raw ATM PVCs
    PF_APPLETALK         Appletalk                         ddp(7)
    PF_PACKET            Low level packet interface        packet(7)

type:
    SOCK_STREAM:Provides sequenced, reliable, two-way, connection-based byte streams.An out-of-band data transmission mechanism may be supported.
```
## bind
```
    /*
     * int bind(int sockfd, struct sockaddr *my_addr, socklen_t addrlen);
     * struct sockaddr_in {
     *     short             sin_family;    //e.g. AF_INET
     *     unsigned short    sin_port;      //e.g. htons(3490)
     *     struct in_addr    sin_addr;      //see struct in_addr, below
     *     char              sin_zero[8];   //zero this if you want to
     * };
     *
     * struct in_addr {
     *     unsigned long s_addr;    //load with inet_aton()
     * };
     */
```
## accept

## stat
```
       The following mask values are defined for the file type of the st_mode field:

           S_IFMT     0170000   bit mask for the file type bit field

           S_IFSOCK   0140000   socket
           S_IFLNK    0120000   symbolic link
           S_IFREG    0100000   regular file
           S_IFBLK    0060000   block device
           S_IFDIR    0040000   directory
           S_IFCHR    0020000   character device
           S_IFIFO    0010000   FIFO

       Thus, to test for a regular file (for example), one could write:

           stat(pathname, &sb);
           if ((sb.st_mode & S_IFMT) == S_IFREG) {
               /* Handle regular file */
           }

       Because  tests  of  the above form are common, additional macros are defined by POSIX to allow the test of the
       file type in st_mode to be written more concisely:

           S_ISREG(m)  is it a regular file?

           S_ISDIR(m)  directory?

           S_ISCHR(m)  character device?

           S_ISBLK(m)  block device?

           S_ISFIFO(m) FIFO (named pipe)?

           S_ISLNK(m)  symbolic link?  (Not in POSIX.1-1996.)

           S_ISSOCK(m) socket?  (Not in POSIX.1-1996.)

       The preceding code snippet could thus be rewritten as:

           stat(pathname, &sb);
           if (S_ISREG(sb.st_mode)) {
               /* Handle regular file */
           }
```
