kqueue 其实是epoll在freebsd和macos上的变种。原理和epoll类似，实现不一样。
网上对kqueue对实现介绍对比较少。可参考文章http://people.freebsd.org/~jlemon/papers/kqueue.pdf
比较关键对结构是knote（对应应用层对kevent）和kqueue。
```
int kqueue(void) 
这个函数会生成一个内核kqueue事件队列，返回文件描述符类似epoll的epfd，通过其操作事件队列

 struct kevent { 
     uintptr_t ident；      /* 事件 ID 一般是fd */ 
     short     filter；       /* 事件过滤器 */ 
     u_short   flags；      /* 行为标识 */ 
     u_int     fflags；       /* 过滤器标识值，有时候和data结合使用，感觉用的也不多 */ 
     intptr_t  data；      /* 过滤器数据 */ 
     void      *udata；       /* 应用透传数据，用的不多感觉 */ 
 }；
```