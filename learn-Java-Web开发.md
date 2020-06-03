# Tomcat学习日志
## Tomcat安装

##### 下载地址

[tomcat8下载地址]: http://tomcat.apache.org/download-80

  我是在我的linux系统上安装，因此下载tar.gz格式的。

下载的包，名称为apache-tomcat-8.5.55.tar.gz

下载到linux上后，直接通过命令：

```
tar -xzvf apache-tomcat-8.5.55.tar.gz
```

解压到当前路径下，然后进入到apache-tomcat-8.5.55/bin目录下，执行：

```
./startup.sh
```

运行tomcat容器。

startup.sh其实是调用了tomcat的catalina.sh ，然后传递start命令，将容器拉起来的。 真正tomcat需要被拉起，主要还是catalina.sh。catalina.sh在启停上，支持三种参数：

| 参数  | 含义                                                         |
| ----- | ------------------------------------------------------------ |
| start | 启动tomcat，并且将日志输出到$TOMCAT_HOME/logs/catalina.out文件中 |
| run   | 启动tomcat，将tomcat的打印标准输出和错误输出，输出到当前流中（如控制台） |
| stop  | 停止tomcat容器                                               |

##### tomcat的环境变量

tomcat是java进程，java进程的话，譬如-Xmx设置最大堆内存。这些东西，可以在启动容器前，通过导入环境变量JAVA_OPTS（或者CATALINA_OPTS都可以）然后来设置。譬如如下：

![image-20200602235228066](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20200602235228066.png)

设置JAVA_OPTS后，启动tomcat：

![image-20200602235344110](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20200602235344110.png)

##### Linux将tomcat自启动

  通过如下方式，可以实现tomcat在linux上自启动：

######   step 1

   在/etc/init.d/ 目录下，新建tomcat文件，然后将如下内容拷贝进去：

```
#!/bin/bash
#chkconfig: 2345 96 14
#description: tomcat servlet/jsp
JAVA_HOME=/usr/bin/java
CATALINA_HOME=/opt/tools/apache-tomcat-8.5.55
export JAVA_HOME CATALINA_HOME
exec $CATALINA_HOME/bin/catalina.sh $*
```

注意：前三行不能省略，如果省略，底下运行命令会报错。

第二行： chkconfig: 2345 96 14 是告诉chkconfig命令，在系统级别为2 3 4 5 时，在/etc/rc2.d 、/etc/rc3.d、 /etc/rc4.d、/etc/rc5.d 中，新增一个S96tomcat的文件，该文件是一个软连接，指向/etc/init.d/tomcat，当系统处于2 3 4 5 level的时候，调用该脚本，传递start参数；0 6 未配置，就会在/etc/rc0.d 、/etc/rc6.d 中，新增一个K14tomcat的文件，该文件也是个软连接，当系统处理0 6 level时，调用该脚本，传递stop参数。

###### step 2

修改文件权限

```
chown root:root 
chmod 755 tomcat
```

###### step 3 

执行chkconfig，将服务添加到系统启动中

```
chkconfig --level 2345 tomcat on
```



然后，重启机器，通过jps，即可看到tomcat被启动了。

![image-20200603231001810](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20200603231001810.png)

## tomcat使用配置