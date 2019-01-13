第一步（安装jdk）：
https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html   下载jdk文件
tar -zxvf jdk-8u171-linux-x64.tar.gz    解压文件到本地
sudo mv jdk1.8.0_171  /usr/local/jdk1.8   位移指定文件夹到指定目录下（文件夹名称变成jdk1.8）

第二步（配置jdk环境变量）：
1. 作用于所有用户：vim /etc/profile 
2. 只作用于当前用户：vim ~/.bashrc 
export JAVA_HOME=/usr/local/jdk1.8
export JRE_HOME=${JAVA_HOME}/jre
export CLASSPATH=.:${JAVA_HOME}/lib:${JRE_HOME}/lib
export PATH=.:${JAVA_HOME}/bin:$PATH

文件生效命令
source /etc/profile 或者 sudo source /etc/profile  (非root用户)
source ~/.bashrc 或者 sudo source ~/.bashrc  (非root用户)

第三步（验证是否生效）：
java -version
打印如下：
java version "1.8.0_191"
Java(TM) SE Runtime Environment (build 1.8.0_191-b12)
Java HotSpot(TM) Client VM (build 25.191-b12, mixed mode)