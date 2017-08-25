# Web App Basics
# 网页应用基础知识

---
[Home](https://github.com/gsxab/MiniWebChatRoom/wiki) -> [ExNihilo](https://github.com/gsxab/MiniWebChatRoom/wiki/Part-I-ExNihilo) -> [Front-end Pages](https://github.com/gsxab/MiniWebChatRoom/wiki/Front-end-Pages) -> Web app basics

---

## Composition of a web page / 网页的构成

All pages you see are composed with three parts. HTML+JS+CSS.

你能看到的所有页面都由三部分构成。HTML、JS、CSS。

+ HTML, short for Hyper-Text Marking Language, is the standard marking language on web. It makes up all the static contents of a page. / HTML，即超文本标记语言，是网页使用的标准的标记语言，构成了页面的静态部分。
+ JS, short for javascript, is a light script language. It makes up all the dynamic and interactive contents. / JS，即JavaScript，是轻量级脚本语言，构成网页的动态部分。
+ CSS, short for cascading style sheet, describe the style. / CSS，即层叠样式表，描述的是样式。

## URL & HTTP Protocol / URL及HTTP协议

URL, short for Uniform/Universal Resource Locator, as the name suggests, is a string to locate a resouce. 
An absolute URL is always has a form of `protocol://host:port/path`, in which:
+ `protocol` is a protocol, implies the means and/or method to get the resource. 
+ `host` is where to get the resource, always a domain name or IP address. Specially, `localhost` (and also `127.0.0.1` for ipv4, and `::1` for ipv6) is preserved to refer to the device itself.
+ `port` is a specific port. For an online device with many online apps, to avoid they mixing their data, every data package will be send with a special number, from 1 to 65535, (called port number), and the data package will be only sent to the app which has declared to receive package with that number, (called the app listens the port xxx). `port` is always omitted because the `protocol` always provides a default port number. For exmaple, the port number of "http://" default to be 80, and "ftp://" 21, etc.
+ `path` is the path sent to the host to require the resource.

URL，即统一资源定位符，顾名思义，用来定位资源。
绝对URL通常具有`protocol://host:port/path`的形式，其中：
+ `protocol`是协议名称，指的是使用什么协议获取资源。
+ `host`是主机，通常是域名或ip地址。特别地，`localhost`(ipv4的`127.0.0.1`，ipv6的`::1`)一词被保留用于访问设备自身。
+ `port`是指定的端口号。如果一个设备上有很多联网的应用，为了避免分不清发来的数据是谁的，数据包会带着一个特定的数字，从1到65535不等，称为端口号，然后数据包会被发送给声明要接收带有那个数字的数据包的程序，称为程序监听某个端口。端口号经常被省略因为协议通常有默认的端口号，比如HTTP协议是80，FTP协议是21，等等。
+ `path`是发送给主机的获得资源所要的路径。

HTTP, short for Hyper-Text Transport Protocol, is the protocol of web. It regulates devices should work in a special method, called Request/Response Mechanism. First a device send a request, then the other one send a response. The often used methods are `GET` and `POST`.

HTTP，即超文本传输协议，是web访问的协议。协议规定了一种请求响应机制，即设备发送一个请求，另一端返回一个响应。通常使用的方法是`GET`和`POST`。

When using the GET method, sometimes a string like `?arg1=val1&arg2=val2` is appended, which means to request with two parameters, one named arg1 with value val1 and another arg2 val2.

当使用GET方法时，有时URL后面还会接一个形如`?arg1=val1&arg2=val2`的字符串，这表示请求时带参数，一个名为arg1值为val1，另一个名为arg2值为val2。

About GET and POST:
+ GET appends data to url, so it is also visible to the browser and other users. History and bookmarks can record the data you send, your browser will cache your data, and the data is also recorded in the history file of the server. On the contrary, POST method send another data separately. So it is less convenient to make bookmarks and history but a little safer to transport data.
+ So you should use get when you expect:
 - The url can be hand input in the address bar.
 - The url with data can be made bookmarks, in browser history
 - The url with data can be shared to others.
 and otherwise post is recommended.
For example, in a login page, `http://xxx.xxx.xx.xx/afterlogin.html?name=abc&password=123` is obviously not expected for it expose password to everyone and can be shared to anyone to login as the account "abc". In this case, we use post.
+ Another standard for choosing GET and POST
 - GET is a query without side-effect.
 - POST usually changes the state of something.
 - Consider POST if it is a query with sensitive data.

关于GET和POST：
+ GET在URL末尾添加内容，所以对浏览器和其他用户也可见，浏览器也会对其产生历史记录、书签、缓存，且服务器端会记录这个访问请求数据。相对地，POST采用独立的方式传送数据，所以没这么方便但会安全一些。
+ 所以以下情况需要使用GET：
 - 你希望这个url可以手动输入
 - 你希望这个带数据的url可以被存为书签、历史
 - 你希望这个带数据的url可以被分享
其他情况下建议使用POST
+ 另一种区分方式：
 - GET用于类似查询的请求，即只读的请求
 - POST用于类似改变一些状态的请求
 - 如果有敏感数据，考虑POST

## Tomcat basics -- directory structure / Tomcat基础 —— 目录结构

Tomcat is written in Java on Linux, so its directory structure obeys the normal structure on linux. 

Tomcat是在linux上写的Java程序，所以目录结构符合Linux命名规范。

+ bin: binary executable files. / 二进制可执行文件
+ conf: configuration files. / 配置文件
+ lib: libraries. / 库
+ logs: log files. / 日志文件
+ temp: temporary files. / 临时文件

And others are: / 然后其他的文件夹有：
+ Webapps: web apps. / web应用

Some important files and dirs: / 一些重要的文件和文件夹：
+ ./bin/startup.bat (Windows) & ./bin/startup.sh (Linux) : batch files for Windows cmd & Linux shell, used to start up. / windows的命令行和linux的shell的批处理文件，用于开启。
+ ./bin/shutdown.bat (Windows) & ./bin/shutdown.sh (Linux) : batch files for Windows cmd & Linux shell, used to shut down. / windows的命令行和linux的shell的批处理文件，用于关闭。
+ ./conf/server.xml : the configuration of the server, in which a line says `<connector port="8080" protocol="HTTP/1.1">`, and that is the conf. of port and protocol. / 服务器配置，其中`<connector port="8080" protocol="HTTP/1.1">`一行即为监听的端口及使用的协议。
+ ./WebApps/ROOT/ : the root directory of the "website" localhost:8080.

## Tomcat basics -- startup, access & shutdown / Tomcat基础：启动、访问和关闭

To start up it, use cmd/shell to `cd` to the directory, and then run the startup script. / 启动，使用命令行工具或shell进入tomcat所在的文件夹，然后运行启动脚本。

Windows:
``` cmd
DIR> cd apache-tomcat-VERSION
DIR/apache-tomcat-VERSION> ./bin/startup.bat
```
Linux:
``` shell
DIR$ cd apache-tomcat-VERSION
DIR/apache-tomcat-VERSION$ ./bin/startup.sh
```

After started up, we are supposed not to close the cmd/terminal window, and then it is running. When you enter the URL `http://localhost:8080/` on the browser of the same device, you will see the default index of tomcat. That is what is in the ./Webapps/ROOT by default.

当启动后，不要直接把窗口关掉，这时就已经后台运行了。如果时你在这台机器浏览器输入URL`http://localhost:8080/`，就会看到Tomcat的默认主页面。这就是./Webapps/ROOT下的默认内容。