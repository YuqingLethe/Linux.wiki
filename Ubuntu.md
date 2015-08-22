Ubuntu下搭建LAMP服务器

本文讲述如何在Ubuntu下搭建LAMP服务器的大体流程
LAMP = Linux + Apache + MySQL + PHP
1. 安装Apache2
搭建LAMP服务器第一步是安装Apache2，在Ubuntu下简单到只需如下一行命令：
`$ sudo apt-get install apache2`
2. 安装PHP
安装PHP需要安装两个包，一是PHP5本身，二是Apache2的PHP模块，安装命令如下：
`$ sudo apt-get install php5 libapache2-mod-php5`
3. 安装MySQL
安装MySQL需要安装服务端程序mysql-server、PHP的MySQL扩展php5-mysql， 同时一般还会安装MySQL的命令行客户端mysql-client：
`$ sudo apt-get install mysql-server mysql-client php5-mysql`
注意：安装过程中的root账户密码你可以随便填，反正第一次用这个密码你一定无法登陆， 下面我们将叙述如何解决该问题