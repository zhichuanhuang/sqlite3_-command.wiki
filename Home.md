# sqlite3一些常用命令
.tables:显示此数据库中的所有表,我这个库中只有一个表stu_table;

.show:显示格式的配置情况(一会我们显示表中数据的时候就会看到效果);

.schema:建表的模式(就是建表语句,个人观点);

.mode:显示的格式,首先输入查询语句,在.show下的图中,我们看到mode默认是list,我目前用到了line和column模式如图:

.mode list;

.mode line;

.mode column;

.headers on:显示字段名;

 .separator:分隔符,默认是"|",我现在改成",";

.separator ","