## 下载maven的最新版本（本次使用3.3.9）
## 解压maven设置环境变量并source生效
     JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_40.jdk/Contents/Home
     MAVEN_HOME=/Users/jason/Documents/maven3.3.9
     PATH=$MAVEN_HOME/bin:$PATH
     export JAVA_HOME
     export MAVEN_HOME
     export PATH

## 创建maven本地仓库，进入maven安装目录conf/setting设置本地仓库路径
<localRepository>/Users/jason/Documents/repo</localRepository>

注意repo的事先已创建目录

## 测试maven是否成功
    在终端输入 mvn -v  结果如下表示成功：

jasondeMacBook-Air:~ jason$ mvn -v
Apache Maven 3.3.9 (bb52d8502b132ec0a5a3f4c09453c07478323dc5; 2015-11-11T00:41:47+08:00)
Maven home: /Users/jason/Documents/maven3.3.9
Java version: 1.8.0_40, vendor: Oracle Corporation
Java home: /Library/Java/JavaVirtualMachines/jdk1.8.0_40.jdk/Contents/Home/jre
Default locale: zh_CN, platform encoding: UTF-8
OS name: "mac os x", version: "10.11.4", arch: "x86_64", family: "mac"
jasondeMacBook-Air:~ jason$

## 在eclipse中整合maven
     最新的mars中都自带maven插件，只需要在偏好设置中做些配置

### 解决catalog报错问题
  
### 设置安装路径

### 指定用户配置项，指定本地加载仓库

### 创建一个mavne项目



### 配置项目相关信息

### 选中项目右键properties 找到maven下如下选项将maven项目转换为maven web 项目，设置web model为3.0，java版本1.8

### 创建一个Dynamic web project 项目 设置server model 为3.0并勾选生成web.xml文件将WebContent下的内容复制到web app目录下，解决maven web项目报错问题。最后打开pom.xml添加对应开发所需要的关联引用架包声明。

