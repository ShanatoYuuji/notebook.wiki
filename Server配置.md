//nginx配置
service nginx restart 重启快
nginx -s reload  ：修改配置后重新加载生效
nginx -s reopen  ：重新打开日志文件
nginx -t -c /path/to/nginx.conf 测试nginx配置文件是否正确
nginx -t 查看错误
关闭nginx：
nginx -s stop  :快速停止nginx
         quit  ：完整有序的停止nginx
其他的停止nginx 方式：
ps -ef | grep nginx
kill -QUIT 主进程号     ：从容停止Nginx
kill -TERM 主进程号     ：快速停止Nginx
pkill -9 nginx          ：强制停止Nginx
启动nginx:
nginx -c /path/to/nginx.conf
平滑重启nginx：
kill -HUP 主进程号
//apt-get删除
http://blog.csdn.net/get_set/article/details/51276609
//ubuntu中文
http://wiki.ubuntu.org.cn/%E9%A6%96%E9%A1%B5
//windows下配置
https://www.cnblogs.com/saysmy/p/6609796.html
//后台启动
http://blog.csdn.net/c1481118216/article/details/53010963
//好用的软件
静态服务资源:FastDFS
服务资源：myCat
//配置
http://www.linuxidc.com/Linux/2016-11/137039.htm
//转发配置 可以写多个upstream 把file配置注释
https://www.cnblogs.com/hanyinglong/archive/2016/02/04/5141504.html
//配置ssl
http://blog.csdn.net/chenggong2dm/article/details/61925938
http://blog.csdn.net/thc1987/article/details/52712272
//静态文件
http://blog.csdn.net/chinabestchina/article/details/73556785
//nginx的作用
http://blog.csdn.net/u012486840/article/details/53098890
//共享session
http://blog.csdn.net/u013490585/article/details/70258470
//文件管理
http://blog.csdn.net/u012453843/article/details/69951920
https://www.linuxidc.com/Linux/2016-07/133485.htm
http://blog.csdn.net/softwave/article/details/54017095
https://www.cnblogs.com/jkko123/p/6490744.html
https://www.cnblogs.com/cnmenglang/p/6251696.html
//cpp环境
http://blog.csdn.net/zhaodan19861107/article/details/6924875
//子系统的使用
https://www.jianshu.com/p/bc38ed12da1d
//子系统的修复
http://blog.sina.com.cn/s/blog_95df78090102wyju.html
Get-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux
https://github.com/DDoSolitary/LxRunOffline/issues/18
https://docs.microsoft.com/en-us/windows/wsl/troubleshooting
//树莓派鸡汤
https://www.zhihu.com/question/39169653/answer/80029466
//图片服务器
https://blog.csdn.net/renhuaniang/article/details/46376039
//图片服务器
http://v.yupoo.com/
