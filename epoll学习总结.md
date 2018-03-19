改进的poll
2.5.44内核

1. int epoll_create(int size);

创建一个epoll的句柄

2. int epoll_ctl(int epfd, int op, int fd, struct apoll_event *event);

epoll的事件注册函数，先注册要监听的事件类型。操作上面创建的句柄。

`op`表示动作：
- EPOLL_CTL_ADD：注册fd到epfd
- EPOLL_CTL_MOD：修改已有fd的监听事件
- EPOLL_CTL_DEL：删除fd

`events`：
- EPOLLIN：文件描述符可读
- EPOLLOUT：文件描述符可写
- EPOLLPRI：
- EPOLLERR：文件描述符发生错误
- EPOLLHUP：文件描述符被挂断
- EPOLLET：边缘触发模式(Edge Triggered)
- EPOLLONESHOT：只监听一次事件

3. int epoll_wait(int epfd, struct epoll_event *event, int maxevents, int timeout);

# 2. epoll使用方法
## 2.1 头文件
`#include <sys/epoll.h>`
## 2.2 创建句柄
`create_epoll(int maxfds)`创建一个epoll句柄。close()关闭句柄。
## 2.3 网络主循环
`nfds = epoll_wait(kdpfd, events, maxevents, -1);`查看可读可写的网络接口
- kdpfd为创建的句柄
- events是一个epoll_event*的指针，用于存储读写事件
- max_events是当前需要监听的所有socket句柄数
- 超时
  - 0马上返回
  - -1一直等下去

```
for( ; ; )  
   {  
       nfds = epoll_wait(epfd,events,20,500);  
       for(i=0;i<nfds;++i)  
       {  
           if(events[i].data.fd==listenfd) //有新的连接  
           {  
               connfd = accept(listenfd,(sockaddr *)&clientaddr, &clilen); //accept这个连接  
               ev.data.fd=connfd;  
               ev.events=EPOLLIN|EPOLLET;  
               epoll_ctl(epfd,EPOLL_CTL_ADD,connfd,&ev); //将新的fd添加到epoll的监听队列中  
           }  
  
           else if( events[i].events&EPOLLIN ) //接收到数据，读socket  
           {  
               n = read(sockfd, line, MAXLINE)) < 0    //读  
               ev.data.ptr = md;     //md为自定义类型，添加数据  
               ev.events=EPOLLOUT|EPOLLET;  
               epoll_ctl(epfd,EPOLL_CTL_MOD,sockfd,&ev);//修改标识符，等待下一个循环时发送数据，异步处理的精髓  
           }  
           else if(events[i].events&EPOLLOUT) //有数据待发送，写socket  
           {  
               struct myepoll_data* md = (myepoll_data*)events[i].data.ptr;    //取数据  
               sockfd = md->fd;  
               send( sockfd, md->ptr, strlen((char*)md->ptr), 0 );        //发送数据  
               ev.data.fd=sockfd;  
               ev.events=EPOLLIN|EPOLLET;  
               epoll_ctl(epfd,EPOLL_CTL_MOD,sockfd,&ev); //修改标识符，等待下一个循环时接收数据  
           }  
           else  
           {  
               //其他的处理  
           }  
       }  
   }
```
