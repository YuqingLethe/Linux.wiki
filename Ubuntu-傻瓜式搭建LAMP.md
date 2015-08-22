###本文讲述如何在Ubuntu下搭建LAMP服务器的大体流程
LAMP = Linux + Apache + MySQL + PHP
> 来源http://changxu.wang/blog/2014/09/24/ubuntu-server/

1. 安装Apache2
搭建LAMP服务器第一步是安装Apache2，在Ubuntu下简单到只需如下一行命令：
`$ sudo apt-get install apache2`

2. 安装PHP
安装PHP需要安装两个包，一是PHP5本身，二是Apache2的PHP模块，安装命令如下：
`$ sudo apt-get install php5 libapache2-mod-php5`
> 我一起装显示libapache那个没有装好，分开装就好了
> _退出mysql用quit_

3. 安装MySQL
安装MySQL需要安装服务端程序mysql-server、PHP的MySQL扩展php5-mysql， 同时一般还会安装MySQL的命令行客户端mysql-client：
`$ sudo apt-get install mysql-server mysql-client php5-mysql`
注意：安装过程中的root账户密码你可以随便填，反正第一次用这个密码你一定无法登陆， 下面我们将叙述如何解决该问题 （我没有出现这个问题，原因是我的mysql是手动配置LAMP文档里面的方法）

###安装完之后后续的链接和确认
####确定安装了phpmyadmin （可以不装）
> 源文件http://changxu.wang/blog/2014/09/24/ubuntu-server/   原版英文版http://tuxtweaks.com/2012/04/installing-lamp-on-ubuntu-12-04-precise-pangolin/

1. 访问http://localhost/phpmyadmin/ 用户名root 密码123   


####测试php安装情况
> 来源http://tech.sina.com.cn/s/2012-04-05/12586913688_2.shtml

1. 在server上找到根目录加进去文件。 默认网站的文件根目录是在/var/www下中  比如我的目录为/var/www/html
1. 现在我们将在该目录中创建一个小型PHP文件(info.php的)在浏览器中调用它。该文件将显示很多关于我们的PHP安装，如安装的PHP版本和有用的一些细节。`sudo vi abc.php`
1. 编辑文件测试的PHP5并获取PHP5安装的详细信息：  文件里面填写 
`<?php`
`phpinfo();`
`?>`
1. 此时访问localhost/info.php可以看到php的信息模块 里面应该有mysql
