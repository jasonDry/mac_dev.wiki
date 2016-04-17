1.jdk下载安装
     通过launchpad—>终端—>查看java的安装目录指令如下：
      /usr/libexec/java_home
   /Library/Java/JavaVirtualMachines/jdk1.8.0_40.jdk/Contents/Home
2.设置jdk环境变量
     创建环境变量配置文件
      touch .bash_profile
     打开编辑文件
      open .bash_profile
     内容如下：
      JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_40.jdk/Contents/Home
     export JAVA_HOME
     如果编译错误，导致vi等unix指令失败使用下面指令修复
export PATH=/bin:/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin

3.测试
     echo $JAVA_HOME



