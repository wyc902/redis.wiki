kqueue 其实是epoll在freebsd和macos上的变种。原理和epoll类似，实现不一样。
网上对kqueue对实现介绍对比较少。可参考文章http://people.freebsd.org/~jlemon/papers/kqueue.pdf
比较关键对结构是knote（对应应用层对kevent）和kqueue。
未完待续～