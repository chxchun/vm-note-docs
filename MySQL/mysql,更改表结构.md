# mysql,更改表结构

语法：alter table 表名 Action  
其中Action可以为以下语句:  

1、add column 列名 类型 [约束]   
        可以为表添加一列，如果没指定first或者after，则在列尾添加一列，否则在指定列添加新列。  
        例：alter table Stu add column score int after Name; //在列为Name的后面添加类为int、列名为score的列。  

     2、add primary key(列名)；  
        将括号内列名添加为主键，如果主键已经存在，则出错。  

     3、add foreign key(列名1) references 表名1(列名2)  
        将本表的列名1设置外键，它的外键为表名1的列名2  
        例：alter table stu1 add foreign key(sid1) references stu2(sid2); //将表stu1中的sid1设置外键，它的外键为表stu2的sid2列。以另一个关系的外键作主关键字的表被称为主表  

        例子：alter table bbs add constraint FK_Relationship_1 foreign key (cat_id) references category (id) on delete restrict on update restrict;  
        解释：给bbs这个表的cat_id字段加一个外键约束，名字叫FK_Relationship_1，依赖于category表的id字段。当有删除或者更新操作的时候出发这个约束.  

     4、add 列名 set default 默认值  
        为列名设置默认值，例：alter table stu add name set default "未知"; //为name设置默认值为“未知”。  


     5、change 旧列名 新列名 类型  
        修改列名，例：alter table Stu change  name  Name varchar(20); //将name修改为Name，注意：不加上类型名会有错。  

     6、modify    //与change的作用相同  

     7、drop 列名  
        删除列， 例：alter table Stu drop score; //将表Stu中的score列删除  

     8、drop primary key  
        删除主键， 例：alter table test drop primary key; //删除表test中的主键，注意：如果主键被定义为自动增长时，删除出错。  

     9、rename as 新表名  
        重命名表。  

         

         
