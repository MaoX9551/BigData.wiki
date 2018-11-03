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
2. 下载zookeeper并解压到当前目录下
<dl>
<dd>详细命令如下(当前使用版本3.4.10):</dd>
<dd>下载: wget http://mirror.bit.edu.cn/apache/zookeeper/zookeeper-3.4.10/zookeeper-3.4.10.tar.gz</dd>
<dd>解压: tar -zxvf zookeeper-3.4.10.tar.gz</dd>
<dd>重命名: mv zookeeper-3.4.10.tar.gz zk3.4.10</dd>
</dl>