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
<span>initLimit=10   - 对于节点最初连接到主节点的超时时间</span>
<span>syncLimit=5   - 主节点和从节点同步操作时的超时时间</span>
<span>dataDir=/opt/zk/cluster/data   - 用于配置内存数据库保目录</span>
<span>clientPort=2181   - 客户端连接的端口号</span>
<span>server.0=master:2888:3888</span>
<span>server.1=slave:2888:3888</span>