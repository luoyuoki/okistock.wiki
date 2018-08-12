## 茉莉股从 0 到 1

### 0 序言
本文将描述微信小程序“茉莉股”从 0到 1，从产品原型到设计到开发到落地的实现过程，记录项目实施的各个环节及重要细节。同时服务端源码，爬虫源码，小程序源码也在 github 上同步开放，供参考。

### 1 项目规划
*凡事预则立，不预则废。*

使用 XMind 列出完成该项目将涉及的所有环节，做到有的放矢。

![](https://github.com/luoyuoki/images/blob/master/okistock/%E9%A1%B9%E7%9B%AE%E8%A7%84%E5%88%92.png?raw=true)

明确实施步骤，制定项目 Roadmap：

![](https://github.com/luoyuoki/images/blob/master/okistock/roadmap.png?raw=true)

并评估各个模块需要完成时间，控制项目进度。

### 2 产品需求定义
该应用用于模拟交易股票，提供港股市场和美股市场值得关注的个股列表，数据从网上获取来源真实（通过爬虫爬取券商网站），但非实时（在股票交易时间段内每 10分钟爬取刷新一次），并提供虚拟资金以供交易，详细需求如下：

![](https://github.com/luoyuoki/images/blob/master/okistock/%E4%BA%A7%E5%93%81%E9%9C%80%E6%B1%82.png?raw=true)

### 3 产品设计
根据产品定义，明确所有需求点共分 5个一级页面，即 5个 Tab 页：

* 港股列表
* 美股列表
* 我的详情页
* 收益排行榜
* 关于说明页  

两个二级页面：

* 欢迎页
* 股票交易页面

一个功能点：

* 消息通知跑马灯 

及未列出的服务端报错页面。


### 4 系统架构
针对产品设计的形态，将该应用的系统结构划分为 5大模块，各模块之间彼此协作完成产品功能，

* 微信小程序端
* 后台 Server 端
* MySQL 数据库
* Redis 缓存
* 爬虫

系统各模块间交互示意如图：

![](https://github.com/luoyuoki/images/blob/master/okistock/%E7%B3%BB%E7%BB%9F%E4%BA%A4%E4%BA%92.png?raw=true)

核心是由爬虫模块驱动，爬虫定时启动上券商网站爬取股票数据，主动更新数据库，同时从 Redis 缓存获取用户股票订单信息，根据爬取到的股价数据判断此股票订单交易是否成功，如成功，则通过 Redis 发布消息。

后台 Server 负责维护用户信息和资产数据的管理，定义 RESTful API，接收微信小程序端请求，通过查询数据库返回响应。如收到股票交易请求，则将股票订单信息存放进 Redis 缓存。如果股票交易成功，收到爬虫端发布的消息，则将 Redis 此订单删除，同时更新用户相关资产数据。

整个应用的系统架构如图：

![](https://github.com/luoyuoki/images/blob/master/okistock/%E7%B3%BB%E7%BB%9F%E6%9E%B6%E6%9E%84%E8%AE%BE%E8%AE%A1.png?raw=true)

### 5 环境准备
实现产品的技术选择有很多，反正根据自己熟悉的来，我选择了 SpringBoot + MyBatis 作服务后台；Tomcat 作 Web 容器；MySQL 数据库；Redis 作缓存；Scrapy 爬虫框架；微信小程序平台。

这里给两个建议，

**1) 使用 Git 管理代码。**

即使只有一个人单干不需要和其他人协同，但通过 Git 可以很方便的记录代码变更历史，同时作为代码备份，还可创建分支自由切换开发环境毫无负担。

**2) 搭建 MVP。**

MVP 即最小可执行产品，先迅速搭建出可运行的最基本的应用结构，然后在此结构基础上增添功能，这样针对每个功能点后台服务端和微信小程序端可以有效的配合开发，快速拿到验证结果，持续完善和迭代。


### 6 服务端
后台 Server 采用目前最流行的 Java 应用框架 SpringBoot 和持久层框架 MyBatis 实现。
这里通过分析一个典型的 *“股票买入成功”* 的应用场景，来探究整个后台的交互工作流程。

![](https://github.com/luoyuoki/images/blob/master/okistock/%E6%9C%8D%E5%8A%A1%E7%AB%AF%E6%B5%81%E7%A8%8B.png?raw=true)

小程序端采用 RESTful 接口请求，由对应的 Controller 层接收，调用 Service 层做业务逻辑处理，具体的数据库操作由 Dao 层负责，所有业务请求响应的处理流程都遵循此链条。

还有一端是监听 Redis，由具体的 Receiver 注册配置 topic，当收到爬虫端发布的消息，也调用 Service 层做业务逻辑处理，再交给 Dao 层负责具体的数据库操作。


### 7 小程序
小程序端未采用任何第三方框架，使用小程序提供的原生组件和 API 开发。

下图是整个小程序端的代码框架

![](https://github.com/luoyuoki/images/blob/master/okistock/%E5%B0%8F%E7%A8%8B%E5%BA%8F%E6%A1%86%E6%9E%B6.png?raw=true)

app.json 和 app.js 提供了小程序运行的基本配置信息和全局变量，pages 目录下包括所有的可见页面，它们通过 http 工具类使用与服务端协定好的 RESTful API 请求相关业务数据，将可复用的布局和样式封装成模板，一些常用颜色和字体也统一规范。

打开该小程序，将首先检查本地是否有存储 openid，如果检查到没有则说明是第一次运行，将向微信服务端请求用户授权，获取用户 openid，昵称及头像信息。

### 8 爬虫


### 9 上线部署

### 10 测试调优

### 11 结语