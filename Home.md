# Welcome to *MiniWebChatRoom* wiki! 
# 欢迎来到*黑暗系聊天室*的wiki！

---

## Preface / 前言

Github is an international website, so I think, it deserves to use English as an international language. But because of my language habit, of course I prefer to use my native language, Chinese. So I have decided to use both in this wiki. If you use only ISO-8859-1 or have no Unicode-compatible font, after each paragraph or slash (/), there might be a series of question marks(?), or even default square block to show that the character can't be displayed, and I am sorry for that. 

Github是国际化的网站，所以我觉得在这里值得使用英语满足国际化所需；但是出于习惯，当然我还是喜欢用中文。所以最后我决定，都用。

---

## Abstract / 简介

The project *MiniWebChatRoom*, formally named *"黑暗系聊天室"*, which means "black/dark-style chatroom", is the first project created for the trainee period after my sophomore year. It is a chatroom in the B/S construction, with the browser side composed with basic HTML, JS, and CSS (as I was a beginner who had little knowledge in frameworks), JSP/Servlets and other things on server written in Java.

这个项目的名字叫*MiniWebChatRoom*，正式名称为*黑暗系聊天室*，是本人大二后实习期间做的第一个项目。这个项目使用的是B/S架构，浏览器端使用的是基础的HTML,JS,CSS制作（因为我还是初学者还不懂得框架），而服务器端使用的是Java编写的JSP/Servlet以及其他东西。

<br/>

The wiki is not only a wiki about how to use the project, but a wiki on how I worked out the project and why I coded like this, that is, a small guide on how to realize your own *MiniWebChatRoom* feature by feature. Of course basic knowledge about JavaSE and database is required.

这个wiki不仅讲述如何使用这个项目的，还会讲解我是如何一个特性一个特性地做出这个项目的，以及我为什么会用这种方式编码。换句话说，这个wiki也可以理解成关于如何写出你们自己的*黑暗系聊天室*的小教程。当然，想跟着做需要一些JavaSE和数据库的基础。

---

## Wiki Catalog / Wiki目录

Guide Part / 教程部分

<ol type='I'>
<li>Ex Nihilo - from Nothing to Basic Version / 从无到有</li>
 <ol>
 <li>Front-End Pages / 前端页面</li>
 <li>Back-Stage Database / 后台数据库</li>
 <li>Servlet & JSP / Servlet和JSP</li>
 </ol>
</li>
<li>Next Work - from V0.1 to V0.3
 <ol>
 <li>Prettification / 美化</li>
 <li>Character Replacing System / 字符替换系统</li>
 <li>Privilege System / 用户特权系统</li>
 </ol>
</li>
<li>Stable Version - from V0.3 to V1.0
 <ol>
 <li>Embedded Smiley / 内置表情包</li>
 <li>Message Length Limit / 消息长度限制</li>
 <li>Session or Cookie / 选择session还是Cookie？</li>
 </ol>
</li>
<li>More pictures - from V1.0 to V1.2
 <ol>
 <li>Avatar System / 头像系统</li>
 <li>The Ctrl+Enter Trick / Ctrl+Enter的实现</li>
 </ol>
</li>
<li>Stop Twinkling - from V1.2 to V2.0
 <ol>
 <li>Welcome, AJAX! / 欢迎AJAX技术</li>
 </ol>
</li>
</ol>

---

## RunTime Prequisition & Reliance / 运行要求及依赖

1. JDK./JDK。

JDK, or *Java&trade;* Development Kit, is essential for Java developers, so no need to bother to list instructions on installation and configuration. Note that the environmental variable `PATH` should be properly configured.

JDK是Java开发中必备的东西，安装和配置不必多说。注意环境变量`PATH`必须设置好。

<small>
[hyperlink to Oracle / 链接](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
</small>

2. Tomcat. / Tomcat。

Apache Tomcat&reg; . Offical website / 官网 ： [http://tomcat.apache.org/]().

It is a project by *the Apache&reg; Software Foundation*. "An open source implementation of the Java Servlet, JavaServer Pages, Java Expression Language and Java WebSocket technologies." A version of .zip (for Windows) or .tar.gz (for Linux) is suggested. After unzipped, it is ready to use.

Tomcat是Apache&reg;基金会的项目。是“An open source implementation of the Java Servlet, JavaServer Pages, Java Expression Language and Java WebSocket technologies”（一个关于Java Servlet、JSP、JEXL、Java WebSocket技术的开源实现）。建议下载一个.zip(Windows)或一个.tar.gz(Linux)，解压以后即可使用。

3. Database, e.g. MySQL. / 数据库，如MySQL.

MySQL is a DBMS of Oracle. The Community edition is under GPL license. My app use MySQL as DB but I don't know about whether my operations will cause compability problems.

MySQL是Oracle旗下的数据库管理系统，其社区版是在GPL协议下的。我用的是这个，而且并不知道是否我的这些操作是否会引起兼容问题。

4. Net. / 网络。

If you are offline, you can only connect and communicate with yourself, and that sounds as if u r mad. If you want to communicate with others, you are supposed to own an IP address to access. It is not restricted to a public IP, a private one in a LAN is also ok, if you share one. 

如果离线的话，你只能和自己联系交流，这简直跟精分了一样。如果你想和其他人通过这个方法联系，你需要一个对方可以访问的IP，当然不一定是公网IP，局域网IP也是可以的，当然这个要求你们在同一局域网。

---

## Features / 提供的功能

1. Account system. / 账号系统。(since 0.1.0)
2. Chatting system. / 聊天系统。(since 0.1.0)
3. Privilege system. / 权限系统。(since 0.1.0)
3. Smiley system. / 表情图系统。(since 0.2.0)
4. Admin HightLight. / 管理员高亮。(since 0.2.0)
5. Avatar system. / 头像系统。(since 1.1.0)

---

## TODO's and FIXME's

1. Password encrypting. / 密码加密。
2. Managing pages for admin and special functions for vip. / 管理员管理界面与vip特权。
3. other. / 其他。