# 关于使用libcurl的注意事项(curl_easy_perform 一直阻塞很长时间没返回)

**1、libcurl与CLOSE_WAIT**  
转载自：[http://blog.sunshow.net/2010/03/libcurl-and-close-wait/](http://blog.sunshow.net/2010/03/libcurl-and-close-wait/)  
调用libcurl下载，然后使用netstat查看发现有大量的TCP连接保持在CLOSE_WAIT状态  

查看libcurl的文档说明，有这样一个选项：  
CURLOPT_FORBID_REUSE  
Pass a long. Set to 1 to make the next transfer explicitly close the connection when done. Normally, libcurl keeps all connections alive when done with one transfer in case a succeeding one follows that can re-use them. This option should be used with caution and only if you understand what it does. Set to 0 to have libcurl keep the connection open for possible later re-use (default behavior).  
也就是说，默认情况下libcurl完成一个任务以后，出于重用连接的考虑不会马上关闭  

如果没有新的TCP请求来重用这个连接，那么只能等到CLOSE_WAIT超时，这个时间默认在7200秒甚至更高，太多的CLOSE_WAIT连接会导致性能问题  
解决方法：  

curl_easy_setopt(curl, CURLOPT_FORBID_REUSE, 1);  
 最好再修改一下TCP参数调低CLOSE_WAIT和TIME_WAIT的超时时间  

**2、libcurl 使用笔记**  
转载自：[http://gcoder.blogbus.com/logs/54871550.html](http://gcoder.blogbus.com/logs/54871550.html)  
libcurl 是一个很不错的库，支持http，ftp等很多的协议。使用库最大的心得就是，不仔细看文档，仅仅看着例子就写程序，是一件危险的事情。我的程序崩溃了， 我怀疑是自己代码写的问题，后来发现是库没用对。不仔细看文档（有时候文档本身也比较差劲，这时除了看仔细外，还要多动脑子，考虑它是怎么实现的），后果 很严重。不加思索的使用别人的库或者代码，有时候很惬意，但是出问题时，却是寝食难安的。  
1. CURLcode curl_global_init(long flags); 在多线程应用中，需要在主线程中调用这个函数。这个函数设置libcurl所需的环境。通常情况，如果不显式的调用它，第一次调用 curl_easy_init()时，curl_easy_init 会调用 curl_global_init，在单线程环境下，这不是问题。但是多线程下就不行了，因为curl_global_init不是线程安全的。在多个线 程中调用curl_easy_int，然后如果两个线程同时发现curl_global_init还没有被调用，同时调用 curl_global_init，悲剧就发生了。这种情况发生的概率很小，但可能性是存在的。  
2. libcurl 有个很好的特性，它甚至可以控制域名解析的超时。但是在默认情况下，它是使用alarm + siglongjmp 实现的。用alarm在多线程下做超时，本身就几乎不可能。如果只是使用alarm，并不会导致程序崩溃，但是，再加上siglongjmp，就要命了 （程序崩溃的很可怕，core中几乎看不出有用信息），因为其需要一个sigjmp_buf型的全局变量，多线程修改它。（通常情况下，可以每个线程一个 sigjmp_buf 型的变量，这种情况下，多线程中使用 siglongjmp 是没有问题的，但是libcurl只有一个全局变量，所有的线程都会用）。  
  具体是类似 curl_easy_setopt(curl, CURLOPT_TIMEOUT, 30L) 的超时设置，导致alarm的使用（估计发生在域名解析阶段），如前所述，这在多线程中是不行的。解决方式是禁用掉alarm这种超时， curl_easy_setopt(curl, CURLOPT_NOSIGNAL, 1L)。  
  这样，多线程中使用超时就安全了。但是域名解析就没了超时机制，碰到很慢的域名解析，也很麻烦。文档的建议是 Consider building libcurl with c-ares support to enable asynchronous DNS lookups, which enables nice timeouts for name resolves without signals.  c-ares 是异步的 DNS 解决方案。  

**3、libcurl 多线程使用注意事项**  
转载自:[http://blog.csdn.net/jaylong35/article/details/6439549](http://blog.csdn.net/jaylong35/article/details/6439549)  
1、问题来源，多线程使用Libcurl导致程序跑一段时间后自己退出，没有明显的异常。找不到合适的BUG。  
 最后通过查看资料和网上找的一些文章，发现，原来是信号处理的问题：  
CURLOPT_NOSIGNAL  

Pass a long. If it is 1, libcurl will not use any functions that install signal handlers or any functions that cause signals to be sent to the process. This option is mainly here to allow multi-threaded unix applications to still set/use all timeout options etc, without risking getting signals. (Added in 7.10)  
If this option is set and libcurl has been built with the standard name resolver, timeouts will not occur while the name resolve takes place. Consider building libcurl with c-ares support to enable asynchronous DNS lookups, which enables nice timeouts for name resolves without signals.  
Setting CURLOPT_NOSIGNAL to 1 makes libcurl NOT ask the system to ignore SIGPIPE signals, which otherwise are sent by the system when trying to send data to a socket which is closed in the other end. libcurl makes an effort to never cause such SIGPIPEs to trigger, but some operating systems have no way to avoid them and even on those that have there are some corner cases when they may still happen, contrary to our desire.   
就是当多个线程都使用超时处理的时候，同时主线程中有sleep或是wait等操作。如果不设置这个选项，libcurl将会发信号打断这个wait从而导致程序退出。  
所以，在使用的时候把这个选项设置成1就可以了.  
curl_setopt(curl, CURLOPT_NOSIGNAL, 1L);  


2、关于libcurl库的初始化和关闭：curl_global_init()和curl_global_cleanup()  
这两个函数并不是线程安全的。所以只能在主线程中进行一次的初始化和清除。  
虽然这个不是一定就会有问题，但是如果不这样处理还是有概率发生的。  

问题: 多线程libcurl运行一段时间后出现崩掉，没有确定的点，没有确定的URL。一直查看源代码没有问题，最后通过debug跟踪发现是在访问SSL的时候出现的crash。http://blog.csdn.net/jaylong35/article/details/6988690  
才想起来openssl是不支持多线程的，要自己做加锁处理。而且libcurl中并没有支持相关的加锁操作。  
解决办法：  
在初始化libcurl的时候为openssl创建一个互斥锁函数，一个回调函数传给openss  
openssl锁l函数原形 ：void (* func )(int ,int , const char * ,int)  
设置方式：CRYPTO_set_locking_callback(void (* func )(int ,int , const char * ,int));  
设置这样一个函数还不够，另外还要配置一个锁id回调函数，这个可以参考openssl多线程下的使用相关。  
id函数原形：unsigned int (*func)(void)  
设置方式：CRYPTO_set_id_callback(unsigned int (*func)(void));  
通过这两个设置就可以解决HTTPS多线程请求出现crash的问题。  

问题: curl_easy_perform 一直阻塞很长时间没返回，  
#0  0xf7746430 in __kernel_vsyscall ()  
<br>#1  0x00580fd6 in poll () from /lib/libc.so.6  
<br>#2  0x081e77fa in Curl_socket_check ()  
<br>#3  0x081ff1ca in Curl_do_perform ()  

解决办法：设超时: curl_easy_setopt(curl, CURLOPT_TIMEOUT, 30L)  