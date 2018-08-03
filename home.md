## qq聊天系统
### 1 注册模块
* 首先在登陆界面上我们添加了注册用户的的选项，在用户点击后我们可以跳转到注册页面。使用swing构建了注册的界面如下图
* ![注册界面](https://github.com/15130140362/savePictureAndOther/blob/master/qq/%E6%B3%A8%E5%86%8C.png)
***
### 2 登录模块
* 设计的界面如下图
* ![登陆](https://github.com/15130140362/savePictureAndOther/blob/master/qq/%E7%99%BB%E9%99%86%E7%95%8C%E9%9D%A2.png)
### 3 用户登录后
* 私聊界面
* ![私聊](https://github.com/15130140362/savePictureAndOther/blob/master/qq/%E8%81%8A%E5%A4%A9%E7%95%8C%E9%9D%A2.png)
### 3.1 不能同时登陆模块
* ![不能同时登陆]
* 每一次用户登录的时候,我们会检测userOnlineList中是否有用相同的用户账号，如果有的话我们呢会让之前的线程停止运行，然后运行当前的线程，实例如下
* ![不能同时登陆](https://github.com/15130140362/savePictureAndOther/blob/master/qq/%E4%B8%8D%E8%83%BD%E5%90%8C%E6%97%B6%E7%99%BB%E9%99%86%E6%A8%A1%E5%9D%97%E7%9A%84%E5%AE%9E%E7%8E%B0.png)
### 4 文件传送模块
* 为了实现发送文件的功能，我们在来聊天界面添加了一个发送文件的按钮，如下图
![文件传送](https://github.com/15130140362/savePictureAndOther/blob/master/qq/%E5%8F%91%E9%80%81%E6%96%87%E6%A1%A3.png)
* 当我们点击发送文件的按钮的时候，会弹出一个文件选择器，用户在这里选择要发送的文件。如图：
* ![选择文件](https://github.com/15130140362/savePictureAndOther/blob/master/qq/%E6%96%87%E4%BB%B6%E4%BC%A0%E8%BE%932.png)
* 当发送了一个文档的时候我们会向自己的对话面板中添加信息，在这里我发送了两个文件，验证重名时的处理：如图
* ![文件发送图](https://github.com/15130140362/savePictureAndOther/blob/master/qq/%E5%8F%91%E9%80%81%E6%96%87%E6%A1%A3.png)
* 接收消息的一方会弹出收到的文件的存储位置，
![提示接收到](https://github.com/15130140362/savePictureAndOther/blob/master/qq/%E6%8E%A5%E6%94%B6%E5%88%B0%E6%96%87%E6%A1%A3.png)
* 接受方每接收到一个消息，会在对话框中添加一个消息，表示收到文件。如下图,在这里我发送了多个消息，
![接收方的提示](https://github.com/15130140362/savePictureAndOther/blob/master/qq/%E6%8E%A5%E6%94%B6%E6%96%B9%E6%B6%88%E6%81%AF%E6%A1%86%E6%8F%90%E7%A4%BA.png)
* 查看F盘接收到的文件，文件成功保存：如下
* ![接受到f盘](https://github.com/15130140362/savePictureAndOther/blob/master/qq/%E6%8E%A5%E6%94%B6%E5%88%B0%E6%96%87%E4%BB%B6.png)
### 5 群聊的实现
* 在这一模框中设计了群聊的界面
* ![群聊](https://github.com/15130140362/savePictureAndOther/blob/master/qq/%E7%BE%A4%E8%81%8A%E5%9B%BE17.png)
* 在这一模块的实现的时候，当加载页面的时候，我们首先从数据库中查询当前用户加入的所有的群的信息，信息，显示在界面的左侧，在右侧我们可以看到群成员的列表，中间为消息显示界面，在发消息的时候，对于所有的群内的成员，我们首先将消息发送到聊天服务器，如果该用户在线，然后转发到该用户所在的客户端，测试如下图：我们使用三个客户端。
* ![群聊](https://github.com/15130140362/savePictureAndOther/blob/master/qq/%E7%BE%A4%E8%81%8A%E5%9B%BE17.png)
* ![群聊](https://github.com/15130140362/savePictureAndOther/blob/master/qq/%E7%BE%A4%E8%81%8A%E5%9B%BE18.png)
* ![群聊](https://github.com/15130140362/savePictureAndOther/blob/master/qq/%E7%BE%A4%E8%81%8A%E5%9B%BE19.png)
### 6 私聊
* 在这一模块中我们在向右侧的成员列表中加入成员的时候为他加入了监听事件，当我们点击头像的时候触发监听的事件，切换到私聊发信息的窗口示例如下图
* ![交流群私聊](https://github.com/15130140362/savePictureAndOther/blob/master/qq/%E7%A7%81%E8%81%8A%E5%9B%BE20.png)
* ![塑料](https://github.com/15130140362/savePictureAndOther/blob/master/qq/%E7%A7%81%E8%81%8A%E5%9B%BE21.png)
* 用户点击群成员列表中的用户头像向dq成功发送消息。
