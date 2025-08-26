<p><h1 align="center">基于Java+Springboot的手机维修管理系统</h1></p>

- <b>完整代码获取地址：从戎源码网 ([https://armycodes.com/](https://armycodes.com/))</b>
- <b>技术探讨、资料分享，请加QQ群：692619798</b> 
- <b>作者微信：19941326836  QQ：952045282</b> 
- <b>承接计算机毕业设计、Java毕业设计、Python毕业设计、深度学习、机器学习</b>
- <b>选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt 一条龙服务</b>
- <b>所有选题地址 ([https://github.com/YuLin-Coder/AllProjectCatalog](https://github.com/YuLin-Coder/AllProjectCatalog)) </b>


## 一、系统介绍
本项目分为用户、管理员、维修员三种角色

### 1、用户：
- 注册、登录、新闻公告、售后申请、申请列表、意见反馈、个人信息、密码修改

### 2、管理员：
- 用户管理、用户管理、栏目管理、网站内容管理、品牌管理、手机类型管理、配件管理、维修订单管理、配件消耗管理、评价管理、意见反馈管理、日志管理、密码修改

### 3、维修员：
- 维系订单管理、配件消耗查询、密码修改

## 二、所用技术

后端技术栈：

- Springboot
- mybatis
- Mysql
- Maven

前端技术栈：
 
- jsp
- bootstrap
- jquery
- ajax

## 三、环境介绍

基础环境 :IDEA/eclipse, JDK1.8, Mysql5.7及以上, Maven3.6, navicat

所有项目以及源代码本人均调试运行无问题 可支持远程调试运行

## 四、页面截图
### 1、用户：
![contents](./picture/picture1.png)
![contents](./picture/picture2.png)
![contents](./picture/picture3.png)
![contents](./picture/picture4.png)
![contents](./picture/picture5.png)
![contents](./picture/picture6.png)
![contents](./picture/picture7.png)
![contents](./picture/picture8.png)
![contents](./picture/picture9.png)
![contents](./picture/picture10.png)
![contents](./picture/picture11.png)
![contents](./picture/picture12.png)
![contents](./picture/picture13.png)
![contents](./picture/picture14.png)

### 2、管理员：
![contents](./picture/picture15.png)
![contents](./picture/picture16.png)
![contents](./picture/picture17.png)
![contents](./picture/picture18.png)
![contents](./picture/picture19.png)
![contents](./picture/picture20.png)
![contents](./picture/picture21.png)
![contents](./picture/picture22.png)
![contents](./picture/picture23.png)
![contents](./picture/picture24.png)
![contents](./picture/picture25.png)
![contents](./picture/picture26.png)
![contents](./picture/picture27.png)
![contents](./picture/picture28.png)
![contents](./picture/picture29.png)
![contents](./picture/picture30.png)
![contents](./picture/picture31.png)
![contents](./picture/picture32.png)

### 3、维修员：
![contents](./picture/picture33.png)
![contents](./picture/picture34.png)
![contents](./picture/picture35.png)
![contents](./picture/picture36.png)

## 五、浏览地址
前台地址：http://localhost:8080/sboot_sjshwxglxt/index/index.action

用户账号密码：zhangsan/123456

后台地址：http://localhost:8080/sboot_sjshwxglxt/admin/index.action

管理员账号密码：admin/admin

维修员账号密码：liqiang/123456

## 六、部署教程
1. 使用Navicat或者其它工具，在mysql中创建对应名称的数据库，并执行项目的sql文件

2. 使用IDEA/Eclipse导入springboot项目，若为maven项目请选择maven，等待依赖下载完成
 
3. 修改application.properties里面的数据库配置,src/main/java/com/SbootSjshwxglxtApplication.java启动后端项目

