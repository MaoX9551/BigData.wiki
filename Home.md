## 实现服务器无密码登录
<ul>
<li>首先保证服务器存在ssh环境， 可以生成一个私人密钥， 如果不存在， 那么使用命令sudo apt-get install ssh来生成ssh环境。</li>
<li>使用命令ssh-keygen -t rsa -P ""生成一个私人key。</li>
<li>实现无密码登录 cd ~/.ssh cat id_rsa.pub >> authentication_keys</li>
<li>测试无密码登录 ssh root@192.168.129</li>
</ul>

## 搭建zookeeper集群
1. 准备两台或两台以上的服务器
*master 127.0.0.1*
*slaver 0.0.0.0*
2. 下载zookeeper并解压到当前目录下并重命名文件
<ul>
<li>详细命令如下(当前使用版本3.4.10):</li>
<li>下载: wget http://mirror.bit.edu.cn/apache/zookeeper/zookeeper-3.4.10/zookeeper-3.4.10.tar.gz</li>
<li>解压: tar -zxvf zookeeper-3.4.10.tar.gz</li>
<li>重命名: mv zookeeper-3.4.10.tar.gz zk3.4.10</li>
</ul>
3. 进入zk目录， 创建集群集群配置目录和数据目录， 并设置zoo.cfg文件
<ul>
<li>命令如下:</li>
<li>cd zk3.4.10</li>
<li>mkdir cluster</li>
<li>mkdir cluster/data</li>
<li>cp conf/zoo.cfg cluster/</li>
</ul>
<h4>设置zoo.cfg的内容如下:</h4>
<p>initLimit=10   - 对于节点最初连接到主节点的超时时间</p>
<p>syncLimit=5   - 主节点和从节点同步操作时的超时时间</p>
<p>dataDir=/opt/zk/cluster/data   - 用于配置内存数据库保目录</p>
<p>clientPort=2181   - 客户端连接的端口号</p>
<p>server.0=master:2888:3888</p>
<p>server.1=slave:2888:3888</p>
4. 将zk3.4.10文件发送到远程服务器slave中
<p>scp -r /opt/zk3.4.10 root@slave:/opt</p>
5. 在创建的文件夹data下创建当前zk节点对象的编号， 对应server.编号， 如 maser 0,slave 1
<p>echo 0 > /opt/zk3.4.10/cluster/data/myid</p>
在slave服务器上也要执行一下<p>echo 1 > /opt/zk3.4.10/cluster/data/myid</p>
6. 启动zookeeper
<p>master: /opt/zk/bin/zkServer.sh restart /opt/zk/cluster/zoo.cfg</p>
<p>slave: /opt/zk/bin/zkServer.sh restart /opt/zk/cluster/zoo.cfg</p>
8. 检测集群是否搭建成功
/opt/zk/bin/zkServer.sh status /opt/zk/cluster/zoo.cfg
