//RedisTemplate的使用
https://www.jianshu.com/p/7bf5dc61ca06
//数据库redis设定时间过期
http://www.redisfans.com/?p=68
//JRedis的使用
http://blog.csdn.net/zmx729618/article/details/56670800
//存储过程
DELIMITER ;;
CREATE PROCEDURE `select_students_count`()
BEGIN

    SELECT count(id) from students;

END;;
DELIMITER ;
//执行
call select_students_count();
//输出执行
CALL `ges_user_count`('1', @count);
select @count
//procedure使用
https://www.cnblogs.com/shihaiming/p/6209914.html
//mybatis特殊字符串
https://blog.csdn.net/qh_java/article/details/50755655
//数据库master slave
https://www.cnblogs.com/gl-developer/p/6170423.html
//resultMap去重
https://www.linuxprobe.com/mybatis-resultmap.html
//mongodb批量导入bosn json
https://blog.csdn.net/alex_bean/article/details/75066745
//mysql执行sql文件日期类型导入出错
mysql.ini文件

sql_mode=STRICT_TRANS_TABLES,ERROR_FOR_DIVISION_BY_ZERO,NO_AUTO_CREATE_USER,NO_ENGINE_SUBSTITUTION
explicit_defaults_for_timestamp = true

增加这个explicit_defaults_for_timestamp = true 重启mysql再导入试试