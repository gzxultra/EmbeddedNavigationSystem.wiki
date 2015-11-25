# Qt embedded software Engineering

## **Features：**

基于ARM2410的百度地图导航和生活信息推荐系统：

* 默认使用外设键盘输入，方便s3c2410用户，设计了支持触摸操作软键盘；
* 使用了baidu placeSuggestion提供以用户输入字符为关键字的周边地址时实推荐；
* 搜索从北京工业大学到用户输入地址的公交/地铁线路，以html展示在触摸屏上，支持拖拽缩放导航路线；
* 用SUBMAIL API将获取到的线路信息（文字）推送到手机上。

## **Snapshot:**

> 主界面：

![picture](http://i12.tietuku.com/d3c9670ccee3e78e.jpg)

> 外设键盘/软键盘 输入拼音，提供周边地点推荐：

![picture](http://i12.tietuku.com/354a95e7b8538104.jpg)

> 支持中文字符关键字（UTF-8）

![中文关键字](http://i12.tietuku.com/f7c5e7055deadf9d.jpg)

> 给出以北京工业大学到指定地点的最佳乘车路线:

![乘车路线](http://i12.tietuku.com/4c5d82a10cc60a76.jpg)

> Debug窗口显示每次HTTP请求Reply信息:

![Debug](http://i12.tietuku.com/695de3a3161f61be.jpg)

> 浏览器窗口下拉给出详细公交路线文字说明:

![详细路线](http://i12.tietuku.com/9e9e2671adb5ae33.jpg)

> 如果输入为空或者号码不是11位则弹窗提示：

![弹窗提醒](http://i12.tietuku.com/f8ee605314f5357e.jpg)

> 短信发送成功：

![短信发送成功](http://i12.tietuku.com/f677108c40b44d68.jpg)

> 导航信息推送到手机，示意图：

![导航信息推送到手机](http://i12.tietuku.com/0c90dc0ea1fae4a4.jpg)


## **How to Build and Run:**

On Macintosh or Linux：

在终端里依次敲入如下命令：

``` bash
git clone https://github.com/gzxultra/arm-thermometer-project.git
cd ./arm-thermometer-project/EmbeddedSystem
qmake
make
./EmbeddedSystem
```

on s3c2410cl board:

首先需要搭建交叉编译环境：

确保你的host主机安装了`Qt（x64/x86 ）`，`GNU gcc（x86/x64 ）`，开发板安装了embedded linux，成功烧写了文件系统，并安装了`qmake(embedded)`， `arm-linux-gcc`，并将开发板连接至host主机。
> 最好使用v4.6以上版本的Qt以保证兼容性。

第二步，为了使用web api，我们需要配置虚拟机和开发板之间的双网卡以共享网络连接，并设置DNS以提供http解析。

1. 修改物理机IP为`192.168.137.1`，做双网卡共享上网的网关使用;
   
2. 修改虚拟机IP和网关，并在GUI界面里设置通用的DNS（如`114.114.114.114`）;
   
   ``` bash
   ifconfig 192.168.137.2
   route add default gw 192.168.137.1
   ```
   
3. 在Xshell里修改开发板IP和DNS;
   
   ``` bash
   ifconfig 192.168.137.3
   vi etc/resolve.conf
   ```
   
   由于博创的arm2410cl开发板在烧写ROM的时候没有写入DNS，resolve.conf文件只读，板子只能ping ip，不能解析url，可以用如下的方法曲线修改resolve.conf：
   ```
   cp -a /etc/* /tmp/whereyoucanwrite/
   mount -o rbind /tmp/whereyoucanwrite /etc
   ```
   然后在 /tmp/whereyoucanwrite 即可修改 resolve.conf

> rbind 当把一个目录挂载到另一个目录下使用这个参数。


第三步，进行交叉编译。

``` bash
# Type on Xshell, mount the path
mount -t nfs -o intr,nolock,rsize=1024,wsize=1024 192.168.137.2:/arm2410cl /mnt/nfs
# Type on Virtual Machine, compile it
/usr/local/Trolltech/embedded-4.4.0/bin/qmake
make
# Type on Xshell，run it
./EmbeddedSystem
```

## **Programming Implementation**
```
.
├── mainwindow.cpp
├── httpmanager.cpp
├── xmlparser.cpp
├── main.cpp
├── httpmanager.h
├── mainwindow.h
├── xmlparser.h
├── EmbeddedSystem.pro
├── mainwindow.ui
└── resource.qrc
├── splash.jpg
├── map.html
```
如图完整的项目包含`main`函数，`mainWindow`，`xmlParser`，`httpManager`三个类，`mainwindow` ui界面等一些资源文件。
* `main`函数是程序入口，创建主程序、启动画面和显示主界面；
* `MainWindow`类负责用户界面，同时包括程序执行逻辑中所有用户操作的信号与信号槽函数；

MainWindow类：
MainWindow类主要负责界面和逻辑执行。
默认构造函数包括对Designer生成的ui对象的布局，软键盘属性的初始化（利用容器对按钮信号和信号草的绑定批处理），等等。
逻辑部分主要是实现Designer中预设的MainWidget自定义槽函数，主要包括：placeSuggest，pushMessage，showSelectedItem，showHtml，writeHtml，btn_clicked等等。
他们大多通过ui的Widget对象获取用户输入或触发的信号，把信息封装交由下层对象处理。

* `httpManager`类负责与`web api`的通信，利用`mainWindow`里信槽传递来的参数进行`GET/POST`，并保存`Reply`信息；

httpManager类：
Qt4.4及以后的版本提供了QNetworkAccessManager，它对C/C++标准库中socket和老版本的post、get等操作进行了封装，提供了异步通信等新的特性，使得编写http应用的过程更加简单。
需要注意，我们仍需要在项目的pro文件里添加网络模块：QT += network。
官方文档指出，你只能在整个应用里声明QNetworkAccessManager对象。于是我们把它作为主窗口MainWindow类的公有成员，在其构造函数中显示地调用构造函数进行初始化，以传址的方式对manager提供widget（因为manager是异步通信的，在widget上显示信息的功能必须在manager中与finished信号绑定的那个槽函数里实现）。
接下来是http操作的逻辑部分，在不同的业务模块中我们通过公有成员设置包括http方法（post/get）、显示部件（listWidget/textBrowser/lineEdit等）、以及reqeust中需要提供的信息（Url/postData），最后分别调用操作函数（pushMessage/placeSuggestion...）。
在httpManager实现中，操作函数（pushMessage/placeSuggestion...）根据http方法和内容生成一个request请求，让其加入异步队列，结束这个工作后立即返回主程序。一旦request成功收到reply，cpu再次回到httpManager。reply完成会返送一个finished信号，该信号与我们自己的定义的finishedSlot绑定，根据http方法的不同再次分到（调用）不同的replyHandler继续执行对reply信息的处理。
在pushMessageReplyHandler()中，根据reply判断短信推送成功与否，提示用户发送成功或需要再次发送。
在placeSuggestReplyHandler()中，把reply的信息存到placeSuggestion.xml中，并调用XmlParser类对xml信息进行处理和显示，在接下来会详细提到解包的过程。

* `xmlParser`类对`httpManager`以`xml`格式保存的`Reply`信息进行解包，并将有用信息反馈在`mainWindow`窗体上。

XmlParser类：
使用QXmlStreamReader是在Qt中读取XML文档的最快且最简单的方式，Qt在4.3以后的版本中核心模块中提供了对它的支持。解析器的工作能力是逐渐递增的，所以它尤其适用于诸如查找XML文档中一个给定的标记符出现的次数、读取内存容纳不了的特大文件、组装定制的数据结构以反映XML文档的内容等。
由于目前只有httpManager类使用了xmlParser，Manager类中使用显式提供的空构造函数对公有成员parser初始化。程序执行过程中，httpManager调用公有成员setShowWidget以传址的方式提供widget，调用readFile成员提供需要解析的xml文件，开始解包。
QXmlStreamReader解析器依靠记号（token）工作。分析baiduPlaceSuggestion发现，我们需要的name属性在result标记的下一层。用skipUnknownToken来跳过一开始的传输控制和一些不需要关注的记号，每次只要调用readNext（）函数，下一个记号就会被读取并变成当前的记号。当我们找到符合条件的name属性时，执行readNameElement私有成员函数，把它保存到一个新生成的listWidgetItem并插入listWidget中。当文件解包完成，此次Http Get获取的placeSuggestion应该显示在主窗口的listWidget上了。
需要注意，每次进行新的parsering前应调用listWidget的clear槽函数清空所有的listWidgetItem。



