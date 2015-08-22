ubuntu下 手动编译安装php,apache ,ubuntu 12.04配置php
并且手动创建php.ini，修改php.ini的默认路径。

一、首先安装MySql：
对于MySql来讲在整个过程中是相对独立的安装，并且我的ubuntu在以前做开发的时候就已经安装了MySql，所以以下只给出安装步骤：
 
1、安装MySql的服务：sudo apt-get install mysql-server
      要注意的是安装过程中会提示你设置mysql的root账户的密码；其他就没什么需要注意的地方了。

2、安装MySql的客户端：sudo apt-get install mysql-client 直接输入安装

3、安装MySql的lib依赖库：sudo apt-get install libmysqlclient15-dev进行安装。
        如果不安装的话会在系统中找不到mysql.h

以上就是MySql的基本安装了。在终端中输入mysql -u root -p 输入密码后 看看能不能进入mysql。
mysql退出用\q

二、安装apache2： 

1、官网下载http://httpd.apache.org/download.cgi，Unix Source: httpd-2.2.24.tar.gz，我下的是2.2.24版本的tar.gz，然后解压tar.gz
* 解压命令 tar zxvf  httpd-2.2.24.tar.gz（*.tar.gz是Linux下常见的归档格式，用tar命令来解压，zxf是参数，z表示解压gz文件，x表示解压，f表示后面跟文件名。有些归档文件是以.tar.bz2结尾的，对于这种文件应该使用`tar xjf`解压。有些归档文件以.tar.xz结尾，应该使用`tar xJf`解压。不同的后缀代表不同的压缩算法。解压后，我们就可以为编译做准备：）
* 目标：把解压出来的文件移动到/usr/src/apache2
     移动文件命令：sudo mv -r httpd-2.2.24 /usr/src/apache2(error)  
* 如果没有apache2文件无法移动的话 手动创建一个sudo mkdir /usr/src/apache2 由于修改/usr/下的文件需要root权限，所以需要加上sodu命令，加输入密码。
* (error)原语句参数应该为cp -rf而非mv   

> 期间出现了sudo unable to resolve host  对应方法如下[Solution of Unable to resolve host](http://blog.csdn.net/ichuzhen/article/details/8241847)
> 具体为：在/etc/hostname里面查看真正的name，然后修改/etc/hosts里面的name 一般在第二行
> 打开文件用vi
> 进入编辑状态按 i = insert  跳出编辑状态用Esc
> 非编辑状态 ：q为退出     ：x为保存退出    ：q！为不保存退出

2、进入/usr/src/apache2/httpd-2.2.24，并且编译安装
      cd /usr/src/apache2/httpd-2.2.24
      ./configure -prefix=/usr/local/apache  -enable-module=so  -enable-rewrite=shared -enable-authn-dbm    
configure的作用是检查系统架构、基础软件、系统库等，如果现有系统的软件不满足安装该软件的依赖关系，configure会报错。configure还可以提供参数启用或关闭软件的功能，可使用的参数可以通过`configure --help`查看。比如说，我们想把软件安装到指定目录可以使用`configure --prefix`参数。configure配置完成的下一步是编译  
                                
      编译完成没错之后
      输入make命令，完成后输入：make install开始安装。

3、安装完成后配置httpd.conf：
      vim /usr/local/apache2/conf/httpd.conf   #用编辑器打开httpd.conf 我用的是vim打开的
      找到#ServerName 将前面的注释符号#去掉  并且将后面的内容改成localhost:80 整句就是：
      ServerName localhost:80
      这样服务启动的时候可以通过localhost来进行访问。
      如果要修改服务器的监听端口的话可以在httpd.conf中查找Listen 80把 后面的80改成你想要的端口，在把ServerName localhost:80 后面的80改成你想要的端口。

4、启动服务:
      cd /usr/local/apache2/bin  #进入/usr/local/apache2/bin目录
      sudo ./apachectl start            #启动apache 服务
      然后打开游览器，输入访问地址localhost看看能否显示It Works，如果可以显示就说明已经安装完成。

三、安装配置PHP5

1、首先安装libxml2库，用来解析xml的的lib库输入:sudo apt-get install libxml2-dev 进行安装

2、官网下载php http://www.php.net/downloads.php 然后解压下载来的tar.gz包
       tar zxvf php-5.4.15.tar.gz                     #解压
       sudo mv -r php-5.4.15  /usr/src/php5  #移动到/usr/src/php5目录下

3、编译安装php
       cd /usr/src/php/php-5.4.15   #进入php所在目录
       ./configure   
       -prefix=/usr/local/php5     #php安装目录
       -with-apxs2=/usr/local/apache2/bin/apxs   #apxs所在的目录，如果没有就sudo find / -name apxs 查询一下所在的目录
       -with-mysql=/usr/      #这个是查找mysql.h的目录，不知道为什么我的mysql.h在/usr/include/中 但是 写这个路径没用必须写/usr/  如果不知道mysql.h在哪就 sudo find / -name mysql.h查找一下
       -with-mysqli=/usr/bin/mysql_config  #mysql_config所在的目录，如果不再这个目录就find一下。
       -with-gd   #打开对gd库的支持，如果应为这个报错，就安装一下gd库
       -with-pear  #打开pear命令的支持
       -with-libxml-dir   #打开对刚刚安装的libxml2的支持

       整条编译语句是：./configure -prefix=/usr/local/php5 -with-apxs2=/usr/local/apache2/bin/apxs -with-mysql=/usr/  -with-mysqli=/usr/bin/mysql_config -with-gd  -with-pear -with-libxml-dir 
      如果编译时出现error的话 一般都是 依赖库lib 出问题，看提示缺少什么依赖库，然后安装一下就行。
      完成后make一下 然后再输入make install进行安装。
