## 实现服务器无密码登录
<ul>
<li>首先保证服务器存在ssh环境， 可以生成一个私人密钥， 如果不存在， 那么使用命令sudo apt-get install ssh来生成ssh环境。</li>
<li>使用命令ssh-keygen -t rsa -P ""生成一个私人key。</li>
<li>实现无密码登录 cd ~/.ssh cat id_rsa.pub >> authentication_keys</li>
<li>测试无密码登录 ssh root@192.168.129</li>
</ul>

## 搭建zookeeper集群
![blockchain](https://ss0.bdstatic.com/70cFvHSh_Q1YnxGkpoWK1HF6hhy/it/
u=702257389,1274025419&fm=27&gp=0.jpg "区块链")

