1. 进入Jenkins主界面后，点击系统管理
 
2. 进入到系统设置
 
3. 在系统管理员邮件地址处填写邮箱，此处的内容需要与下方
SMTP认证一致
 
 
4. 在下方Extended E-mail Notification处配置邮件通知扩展内容
 
SMTP server为SMTP邮件服务器，需要在定义的发件人的邮箱里开通smtp
Default user E-mail suffix为后缀，此处是非必填
然后勾选Use SMTP Authentication，填写发件人的邮箱的帐号密码
Charset和Default Content Type为内容的编码，以及内容展示的类型
 
然后Default Recipients为构建后邮件需要发送到哪些人的邮箱里，多个邮箱以英文模式下的逗号隔开
Default Subject保持默认的值就好：$PROJECT_NAME - Build # $BUILD_NUMBER - $BUILD_STATUS!
Default Content为邮件里的内容，$PROJECT_NAME - Build # $BUILD_NUMBER - $BUILD_STATUS: Check console output at $BUILD_URL to view the results.保持此默认值就好，后面可以自定义内容，以下为html格式的内容
 



5. 接下来在邮件通知处填写内容
 
填写刚才与第4步一样的内容就好

至此，系统配置处的邮件通知功能已配置完毕
 
6. 接下来，新建工程，选择构建一个自由风格的，并输入名字
 
7. 进入到构建界面，在构建处，点击增加构建步骤
 
选择Execute Windows batch command，执行已经写好的python脚本，格式为python 文件位置
 

8. 然后在构建后的操作里进行配置
 
添加一个构建后操作，选择Editable Email Notification
Project Recipient List处填写$DEFAULT_RECIPIENTS，这里获取的是第4步里Default Recipients里填写的收件人
Project Reply-To List处填写$DEFAULT_REPLYTO，这里获取的也是第4步里，Reply-To Address的内容
Content Type，Default Subject，Default Content均为默认值就好，无需改动

Attachments这里为发送邮件时要传的附件，根目录是在C:\Users\用户名\.jenkins\workspace\项目名下，所以如果要上传的附件就在此文件下，就只需填写文件名就行
填写完成后保存，回到主界面
 
执行构建，构建完成后，邮件预览如下
 

