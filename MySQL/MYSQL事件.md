# MYSQL事件

一、前言  
　　自 MySQL5.1.6起，增加了一个非常有特色的功能–事件调度器(Event Scheduler)，可以用做定时执行某些特定任务（例如：删除记录、对数据进行汇总等等），来取代原先只能由操作系统的计划任务来执行的工作。更值得 一提的是MySQL的事件调度器可以精确到每秒钟执行一个任务，而操作系统的计划任务（如：Linux下的CRON或Windows下的任务计划）只能精 确到每分钟执行一次。对于一些对数据实时性要求比较高的应用（例如：股票、赔率、比分等）就非常适合。  
　　事件调度器有时也可称为临时触发器(temporal triggers)，因为事件调度器是基于特定时间周期触发来执行某些任务，而触发器(Triggers)是基于某个表所产生的事件触发的，区别也就在这里。  
　　在使用这个功能之前必须确保event_scheduler已开启，可执行SET GLOBAL event_scheduler = 1;或我们可以在配置my.cnf文件 中加上 event_scheduler = 1  
　　或  
　　SET GLOBAL event_scheduler = ON;  
　　来开启，也可以直接在启动命令加上“--event_scheduler=1”，例如：  
　　mysqld ... --event_scheduler=1  
　　要查看当前是否已开启事件调度器，可执行如下SQL：  
　　SHOW VARIABLES LIKE 'event_scheduler';  
　　或  
　　SELECT @@event_scheduler;  
　　或  
　　SHOW PROCESSLIST;  

二、创建事件(CREATE EVENT)  
　　先来看一下它的语法：　  
　　CREATE EVENT [IFNOT EXISTS] event_name  
　　ON SCHEDULE schedule  
　　 [ONCOMPLETION [NOT] PRESERVE]  
　　 [ENABLE | DISABLE]  
　　 [COMMENT 'comment']  
　　 DO sql_statement;  

　　schedule可选值:  
　　 AT TIMESTAMP [+ INTERVAL time]  
　　 | EVERY time [STARTS TIMESTAMP] [ENDS TIMESTAMP]  
time可选值:  
　　 quantity {YEAR | QUARTER | MONTH | DAY | HOUR | MINUTE |  
　　 WEEK | SECOND | YEAR_MONTH | DAY_HOUR | DAY_MINUTE |  
　　 DAY_SECOND | HOUR_MINUTE | HOUR_SECOND | MINUTE_SECOND}  

　　[ON COMPLETION [NOT] PRESERVE]可以设置这个事件是执行一次还是持久执行，默认为NOT PRESERVE。  
　　[ENABLE | DISABLE]可是设置该事件创建后状态是否开启或关闭，默认为ENABLE。  

　　[COMMENT 'comment']可以给该事件加上注释。  

　　1) 首先来看一个简单的例子来演示每秒插入一条记录到数据表　  

USE test;  

CREATE TABLE aaa (timeline TIMESTAMP);  
CREATEEVENT e_test_insert  
ONSCHEDULE EVERY 1 SECOND  
DO INSERTINTO test.aaa VALUES(CURRENT_TIMESTAMP);  
等待3秒钟后，再执行查询看看：  
mysql> SELECT * FROM aaa;  

　　+---------------------+  

　　| timeline |  

　　+---------------------+  

　　| 2007-07-18 20:44:26 |  

　　| 2007-07-18 20:44:27 |  

　　| 2007-07-18 20:44:28 |  

　　+---------------------+  

　　  

　　2) 5天后清空test表：　  
CREATE EVENT e_test  
ONSCHEDULE AT CURRENT_TIMESTAMP + INTERVAL 5 DAY  
　　 DO TRUNCATETABLE test.aaa;  

　　3) 临时关闭事件  
　　ALTER EVENT e_test DISABLE;  

　　4) 开启事件  
　　ALTER EVENT e_test ENABLE;  

　　5) 将每天清空test表改为5天清空一次：  
　　ALTER EVENT e_test  
　　 ON SCHEDULE EVERY 5 DAY;  

三、删除事件(DROP EVENT)  
　　DROP EVENT [IF EXISTS] event_name  
　　  

