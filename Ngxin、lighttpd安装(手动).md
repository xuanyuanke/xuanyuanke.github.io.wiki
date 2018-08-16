
一、安装准备

首先由于nginx的一些模块依赖一些lib库，所以在安装nginx之前，必须先安装这些lib库，这些依赖库主要有g++、gcc、openssl-devel、pcre-devel和zlib-devel 所以执行如下命令安装

    $   yum install gcc-c++  
    $   yum install pcre pcre-devel  
    $   yum install zlib zlib-devel  
    $   yum install openssl openssl--devel  


 
二、安装Nginx

 

安装之前，最好检查一下是否已经安装有nginx

    $   find -name nginx  

如果系统已经安装了nginx，那么就先卸载

    $   yum remove nginx  

首先进入/usr/local目录

    $   cd /usr/local  

从官网下载最新版的nginx

    $   wget http://nginx.org/download/nginx-1.7.4.tar.gz  

解压nginx压缩包

    $   tar -zxvf nginx-1.7.4.tar.gz  

会产生一个nginx-1.7.4 目录，这时进入nginx-1.7.4目录

    $   cd  nginx-1.7.4  

接下来安装，使用--prefix参数指定nginx安装的目录,make、make install安装

    $   ./configure  $默认安装在/usr/local/nginx   
    $   make  
    $   make install      


如果没有报错，顺利完成后，最好看一下nginx的安装目录

    $   whereis nginx  


安装完毕后，进入安装后目录（/usr/local/nginx）便可以启动或停止它了。

三、安装lightpd
     

     $  wget https://download.lighttpd.net/lighttpd/releases-1.4.x/lighttpd-1.4.50.tar.gz
     $  tar -zxvf lighttpd*
     $ ./configure --prefix=/usr/local/lighttpd   (这一步可能出现bzip2找不到安装依赖包  yum install gcc glib2-devel openssl-devel pcre-devel bzip2-devel gzip-devel zlib-devel  )
     $ make && make install
     复制doc/config文件夹配置文件到/usr/local/lighttpd
     创建/var/log/lighttpd文件夹
     注释掉lighttpd.conf 中
     $server.use-ipv6 = "enable"
     $server.username = "lighttpd"
     $server.groupname = "lighttpd"
     $sudo ./lighttpd -f ../config/lighttpd.conf 
     至此安装完成 

四、开启80端口
    $firewall-cmd --zone=public --add-port=80/tcp --permanent 
    $命令含义：
    $--zone #作用域
    $--add-port=80/tcp  #添加端口，格式为：端口/通讯协议
    $--permanent   #永久生效，没有此参数重启后失效
重启防火墙：

    $systemctl stop firewalld.service  
    $systemctl start firewalld.service  

或者：

    $firewall-cmd  --reload
     


