# Linux 查看io状态

iostat 安装  
ubuntu:  sudo apt-get install sysstat  
centos: sudo yum install sysstat  

查看TPS和吞吐量信息  
[root@controller ~]#iostat -d -k 1 10  
Device:         tps    kB_read/s    kB_wrtn/s    kB_read    kB_wrtn  
sda              19.00         0.00       112.00          0        112  
sda1              0.00         0.00         0.00          0          0  
sda2              0.00         0.00         0.00          0          0  
sda3              0.00         0.00         0.00          0          0  
sda4              0.00         0.00         0.00          0          0  
sda5              3.00         0.00        16.00          0         16  
sda6              0.00         0.00         0.00          0          0  
sda7            16.00         0.00        96.00          0       96  
tps:该设备每秒的传输次数，一次传输的意思是“一次I/O请求”  
kB_read/s：每秒从设备读取的数据量  
kB_wrtn/s ：每秒向设备写入的数据量  
kB_read ：读取的总数据量  
kB_wrtn ：写入的总数量数据量  
使用-x获得更多信息  
查看设备使用率（%util）、响应时间（await）  
[root@controller ~]#iostat -d -x  -k 1 10  
Device:         rrqm/s   wrqm/s   r/s   w/s      rkB/s    wkB/s   avgrq-sz avgqu-sz   await  svctm  %util  
sda               0.00       22.00  0.00 18.00     0.00   160.00    17.78     0.07         3.78   3.78   6.80  
sda1              0.00       0.00   0.00  0.00      0.00     0.00     0.00        0.00         0.00   0.00   0.00  
sda2              0.00       0.00   0.00  0.00      0.00     0.00     0.00        0.00         0.00   0.00   0.00  
sda3              0.00      15.00  0.00  2.00      0.00    68.00    68.00      0.01         6.50   6.50   1.30  
sda4              0.00       0.00   0.00  0.00      0.00     0.00     0.00        0.00         0.00   0.00   0.00  
sda5              0.00       0.00   0.00   0.00     0.00     0.00     0.00        0.00         0.00   0.00   0.00  
sda6              0.00       0.00   0.00  0.00      0.00     0.00     0.00        0.00         0.00   0.00   0.00  
sda7              0.00      7.00  0.00 16.00     0.00    92.00    11.50     0.06        3.44   3.44   5.50  
rrqm/s:   每秒进行 merge 的读操作数目.即 delta(rmerge)/s  
wrqm/s:  每秒进行 merge 的写操作数目.即 delta(wmerge)/s  
r/s:           每秒完成的读 I/O 设备次数.即 delta(rio)/s  
w/s:         每秒完成的写 I/O 设备次数.即 delta(wio)/s  
rsec/s:    每秒读扇区数.即 delta(rsect)/s  
wsec/s: 每秒写扇区数.即 delta(wsect)/s  
rkB/s:      每秒读K字节数.是 rsect/s 的一半,因为每扇区大小为512字节.(需要计算)  
wkB/s:    每秒写K字节数.是 wsect/s 的一半.(需要计算)  
avgrq-sz: 平均每次设备I/O操作的数据大小 (扇区).delta(rsect+wsect)/delta(rio+wio)  
avgqu-sz: 平均I/O队列长度.即 delta(aveq)/s/1000(因为aveq的单位为毫秒).  
await:    平均每次设备I/O操作的等待时间(毫秒).即 delta(ruse+wuse)/delta(rio+wio)  
svctm:  平均每次设备I/O操作的服务时间 (毫秒).即 delta(use)/delta(rio+wio)  
%util:     一秒中有百分之多少的时间用于 I/O 操作,或者说一秒中有多少时间 I/O 队列是非空的.即 delta(use)/s/1000 (因为use的单位为毫秒)  
(如果 %util 接近 100%,说明产生的I/O请求太多,I/O系统已经满负荷,该磁盘可能存在瓶颈.  
%util：在统计时间内所有处理IO时间，除以总共统计时间。例如，如果统计间隔1秒，该设备有0.8秒在处理IO，而0.2秒闲置，那么该设备的%util = 0.8/1 = 80%，所以该参数暗示了设备的繁忙程度。一般地，如果该参数是100%表示设备已经接近满负荷运行了（当然如果是多磁盘，即使%util是100%，因为磁盘的并发能力，所以磁盘使用未必就到了瓶颈）。  
)  

同时可以安装iotop查看io实时情况。  

