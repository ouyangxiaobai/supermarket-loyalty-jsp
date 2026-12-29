# 超市会员积分管理系统

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/49019) · [GitHub](https://github.com/ouyangxiaobai/supermarket-loyalty-jsp) · [Gitee](https://gitee.com/asdfasdasdfe/supermarket-loyalty-jsp)

系统连接会员卡、消费积分和礼品兑换三类业务。会员从前台查询积分，工作人员在后台维护会员卡和兑换商品、查看业务统计。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 会员门户

![会员门户](docs/1.png)

### 会员登录

![会员登录](docs/2.png)

### 管理端登录

![管理端登录](docs/3.png)

### 统计图表

![统计图表](docs/4.png)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 14 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE jf CHARACTER SET utf8mb4;
USE jf;
SOURCE schema.sql;
~~~

## 部署应用

将 src 加入源码路径，WebContent 设为 Web 根目录。为 Tomcat 进程设置 DB_USERNAME 和 DB_PASSWORD 环境变量，核对 [DBO 数据库连接](src/com/util/DBO.java) 中的主机和端口。后台入口为 admin/login.jsp。

建议使用隔离的 JDK 8、Tomcat 8.5 和 MySQL 5.7 环境。按文末清单补齐有权使用的依赖，将业务依赖放入 WEB-INF/lib。Servlet 和 JSP API 由容器提供。

若 Tomcat 使用 8080 端口，部署上下文设为 `/jf`，访问 `http://localhost:8080/jf/`。
请勿将本机数据库口令提交到仓库。

## 功能检查

建立测试会员、会员卡和兑换商品。录入一笔消费后检查积分变化，再完成一次兑换，核对 dh 与 dhsp 表中的业务记录。

## 原工程依赖清单

下列文件名从原工程提取，仅用于定位依赖，不包含二进制文件。旧工程可能同时保留同一组件的多个版本，部署前请核对兼容性。

~~~text
FCKeditor-2.3.jar
commons-beanutils.jar
commons-collections.jar
commons-digester.jar
commons-fileupload.jar
commons-lang.jar
commons-logging.jar
commons-validator.jar
gnujaxp.jar
iText-2.1.5.jar
jakarta-oro.jar
jcommon-1.0.17.jar
jfreechart-1.0.14-experimental.jar
jfreechart-1.0.14-swt.jar
jfreechart-1.0.14.jar
junit.jar
msbase.jar
mssqlserver.jar
msutil.jar
mysql-connector-java-8.0.11.jar
servlet.jar
struts-legacy.jar
struts.jar
swtgraphics2d.jar
~~~

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
