## 实现服务器无密码登录
<ul>
<li>1</li>
<li>2</li>
<li>3</li>
<li>4</li>
</ul>
1.首先保证服务器存在ssh环境， 可以生成一个私人密钥， 如果不存在， 那么使用命令sudo apt-get install ssh来生成ssh环境。
> 2.使用命令ssh-keygen -t rsa -P ""生成一个私人key。
> 3.实现无密码登录 cd ~/.ssh cat id_rsa.pub >> authentication_keys
> 4.测试无密码登录 ssh root@192.168.129
