###首先配置Postfix
> 环境Ubuntu14.04 参考链接 https://help.ubuntu.com/community/Postfix

######1. 安装：`sudo apt-get install postfix`
######2. 配置：`sudo dpkg-reconfigure postfix`以下是参数的设置，没有配置好的还可以从/etc/postfix/main.cf 里面设置

* General type of mail configuration: Internet Site
* NONE doesn't appear to be requested in current config
* System mail name: example.com
* Root and postmaster mail recipient: <admin_user_name>
* Other destinations for mail: server1.example.com, example.com, localhost.example.com, localhost
* Force synchronous updates on mail queue?: No
* Local networks: 127.0.0.0/8
* Yes doesn't appear to be requested in current config
* Mailbox size limit (bytes): 0
* Local address extension character: +
* Internet protocols to use: all

######3. 更改mailbox类型 `sudo postconf -e 'home_mailbox = Maildir/'`注：postconf -e和在mail.cf自己写是一回事，-e for edit
这个步骤其实为可选操作。mailbox类型可以是mbox或者是maildir，互有优缺点。但如果将来还打算扩展webmail这类应用，最好选为Maildir，这样兼容性更好一些。对于dovecot pop3而言，倒是无所谓了。具体mbox和maildir有什么区别，去参考《postfix权威指南》
######4. `sudo postconf -e 'mailbox_command ='`

###安装配置dovecot
> 由于版本不同，dovecot的文件已然发生变化，原则上遵从http://forum.ubuntu.org.cn/viewtopic.php?f=54&t=170026 一文的步骤，但是文件位置遵照http://blog.csdn.net/supercrsky/article/details/12650739链接来，也可以按照此链接的步骤做。

######编辑/etc/dovecot/conf.d/10-auth.conf  在mechanisms字段加上login，成为这个样子
```
#Space separated list of wanted authentication mechanisms:      
#plain login digest-md5 cram-md5 ntlm rpa apop anonymous gssapi otp skey    
#gss-spnego    
#NOTE: See also disable_plaintext_auth setting.    
auth_mechanisms = plain login  
```
有的是将注视着#的一行去掉，要仔细找，下面这个在文件开头 
``` 
    #Disable LOGIN command and all other plaintext authentications unless     
    #SSL/TLS is used (LOGINDISABLED capability). Note that if the remote IP     
    #matches the local IP (ie. you're connecting from the same computer), the     
    #connection is considered secure and plaintext authentication is allowed.     
    disable_plaintext_auth = yes ``` 
```
在最后将auth-sql.conf.ext去掉注释，并把第一个注释掉

```
 #!include auth-system.conf.ext    
 #Use the SQL database configuration rather than any of these others.      
 !include auth-sql.conf.ext    
 #!include auth-ldap.conf.ext    
 #!include auth-passwdfile.conf.ext    
 #!include auth-checkpassword.conf.ext    
 #!include auth-vpopmail.conf.ext    
 #!include auth-static.conf.ext 
```   