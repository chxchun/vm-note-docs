# MYSQL sql_mode说明

### 说明  
- **ONLY_FULL_GROUP_BY**: 对于GROUP BY聚合操作，如果在SELECT中的列，没有在GROUP BY中出现，那么这个SQL是不合法的，因为列不在GROUP BY从句中  
- **NO_AUTO_VALUE_ON_ZERO**: 该值影响自增长列的插入。默认设置下，插入0或NULL代表生成下一个自增长值。如果用户希望插入的值为0，而该列又是自增长的，那么这个选项就有用了。  
- **STRICT_TRANS_TABLES**：在该模式下，如果一个值不能插入到一个事务中，则中断当前的操作，对非事务表不做限制  
- **NO_ZERO_IN_DATE**：在严格模式下，不允许日期和月份为零  
- **NO_ZERO_DATE**：设置该值，mysql数据库不允许插入零日期，插入零日期会抛出错误而不是警告  
- **ERROR_FOR_DIVISION_BY_ZERO**：在insert或update过程中，如果数据被零除，则产生错误而非警告。如果未给出该模式，那么数据被零除时MySql返回NULL  
- **NO_AUTO_CREATE_USER**: 禁止GRANT创建密码为空的用户  
- **NO_ENGINE_SUBSTITUTION**：如果需要的存储引擎被禁用或未编译，那么抛出错误。不设置此值时，用默认的存储引擎替代，并抛出一个异常  
- **PIPES_AS_CONCAT**：将"||"视为字符串的连接操作符而非或运算符，这和Oracle数据库是一样是，也和字符串的拼接函数Concat想类似  
- **ANSI_QUOTES**：启用后，不能用双引号来引用字符串，因为它被解释为识别符  

### 查看与修改  
1、查看全局设置  
```no
SELECT @@GLOBAL.sql_mode;
```
2、查看当前会话设置  
```no
SELECT @@SESSION.sql_mode;
```
3、修改全局设置  
```no
SET GLOBAL sql_mode='对应模式';
或者配置文件添加：
sql_mode='对应模式';

注意：修改后所有重新连接的会话都默认使用该模式
```
1、修改当前会话配置  
```no
SET GLOBAL sql_mode='对应模式';

关闭会话后失效
```
