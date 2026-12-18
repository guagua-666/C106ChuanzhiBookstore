<p><h1 align="center">106.书城管理系统</h1></p>

###  获取完整源码和sql数据库文件（完全免费）: 微信: littlepinia88 qq：1104515926
###  所有项目以及源代码本人均调试运行无问题 可支持远程安装部署调试、定制修改、代码讲解

## 项目介绍

基于jsp+servlet的书城管理系统：前端 jsp、jquery，后端 servlet，角色分为管理员、用户；集成商品购买、商品管理、订单管理、公告管理等功能于一体的系统。

### 访问与账号

- 访问地址：http://localhost:8080/
- 登录地址：http://localhost:8080/client/login.jsp
- 用户：madan 123456
- 管理员：admin 123456

### 技术实现

- 前端：JSP / jQuery
- 后端：Servlet + JDBC
- 数据访问：JDBC
- 项目类型：JSP / Servlet Web 应用

### 核心代码模块

- 核心类：ActiveUserServlet、AddCartServlet、AddNoticeServlet、AddProductServlet、CallBackServlet、ChangeCartServlet、ChangeOrderStateServlet、CheckImageServlet、CreateOrderServlet、DelOrderByIdServlet、DeleteNoticeServlet、DeleteProductServlet
- 页面文件：index.jsp、privilege.jsp、home.jsp、login.jsp、welcome.jsp、add.jsp、edit.jsp、error.jsp、list.jsp、view.jsp

### 主要功能

#### 用户

- 基本功能：登录、注册、退出
- 网站首页：主导航栏，全局搜索，轮播图，公告版，本周热卖
- 商品购买：分类导航，图书列表展示，图书详情，购买，购物车，结账，填收货地址，在线支付
- 我的账户：用户信息查看与修改，订单查询，订单删除，订单详情

#### 管理员

- 商品管理：商品信息的增删改查，多条件搜索查询
- 销售榜单：输入年份和月份，点击下载csv表格的榜单数据
- 订单管理：查询前台用户下单数据，订单详情，订单删除
- 公告管理：公告信息的增删改查

## 环境

- <b>IntelliJ IDEA 2021.3</b>

- <b>Mysql 5.7.26</b>

- <b>Tomcat 7.0.73</b>

- <b>JDK 1.8</b>

## 运行截图
![](screenshot/1.png)

![](screenshot/2.png)

![](screenshot/3.png)

![](screenshot/4.png)

![](screenshot/5.png)

![](screenshot/6.png)

![](screenshot/7.png)

![](screenshot/8.png)

![](screenshot/9.png)

![](screenshot/10.png)

![](screenshot/11.png)

![](screenshot/12.png)