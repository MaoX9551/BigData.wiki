### 1.下载hadoop的jar
<p>sudo wget http://mirrors.tuna.tsinghua.edu.cn/apache/hadoop/common/hadoop-2.9.0/hadoop-2.9.0.tar.gz</p>
## 解压jar并进入加压后的hadoop目录
<p>sudo tar -zxvf hadoop-2.9.0.tar.gz</p>
<p>cd hadoop2.9.0</p>

### 2.在当前目录下创建tmp data name, 用于存放Hadoop执行的数据文件等等
<p>mkdir tmp data name</p>

### 3.进入Hadoop配置目录配置hadoop-env.sh, 主要配置JAVA_HOME和HADOOP_HOME
<p>vi /opt/hadoop2.9.0/etc/hadoop/hadoop-env.sh</p>
<p>编辑export JAVA_HOME=/opt/jdk1.8.0 和 export PATH=$PATH:/opt/hadoop/bin</p>
<p>确认生效: source /opt/hadoop/etc/hadoop/hadoop-env.sh</p>

### 4.配置yarn-env.sh, 配置JAVA_HOME
<p>vi /opt/hadoop2.9.0/etc/hadoop/yarn-env.sh</p>
<p>export JAVA_HOME=/opt/jdk1.8.0</p>
<p>source /opt/hadoop/etc/hadoop/yarn-env.sh</p>

### 5.编辑主要的配置文件[hadoop主要配置文件](https://github.com/jiangme/BigData/wiki/hadoop%E9%9B%86%E7%BE%A4%E6%90%AD%E5%BB%BA/_edit)
<p>core-site.xml、
hdfs-site.xml、
yarn-site.xml、
mapred-site.xml、</p>

### 6.添加机器节点
<p>vi /opt/hadoop2.9.0/etc/hadoop/slaves</P>
<p>添加服务器名称master, slave</p>

### 7.将Hadoop从master分发到slave
<p>scp -r /opt/hadoop2.9.0 root@slvae:/opt</P>

### 8.启动部署
<p>/opt/hadoop2.9.0/bin/hdfs namenode -format</p>

### 9.启动
<p>/opt/hadoop2.9.0/sbin/start-dfs.sh、/opt/hadoop2.9.0/sbin/start-yarn.sh、或使用/opt/hadoop2.9.0/sbin/start-all.sh</p>

### 10.检测是否创建成功
<p style="color:red;">使用命令: jps 查看是否启动对应的服务</p>