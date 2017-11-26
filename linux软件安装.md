### Rabbitmq

安装Erlang

```shell
cd /usr/local/src/  
mkdir rabbitmq  
cd rabbitmq  
  
wget http://packages.erlang-solutions.com/erlang-solutions-1.0-1.noarch.rpm  
rpm -Uvh erlang-solutions-1.0-1.noarch.rpm  
  
rpm --import http://packages.erlang-solutions.com/rpm/erlang_solutions.asc  
  
sudo yum install erlang 
```

安装RabbitMQ

上传rabbitmq-server-3.4.1-1.noarch.rpm文件到/usr/local/src/rabbitmq/

安装rpm -ivh rabbitmq-server-3.4.1-1.noarch.rpm

RabbitMQ 服务的启动:

```shell
service rabbitmq-server start
service rabbitmq-server stop
service rabbitmq-server restart
```

开机自启动:

```shell
chkconfig rabbitmq-server on
```

配置配置文件:

```Shell
cd /etc/rabbitmq  
cp /usr/share/doc/rabbitmq-server-3.4.1/rabbitmq.config.example /etc/rabbitmq/  
  
mv rabbitmq.config.example rabbitmq.config
```

开启用户远程访问:

```
vi /etc/rabbitmq/rabbitmq.config
```

将`{loopback_users,[]}`之前的##和之后的逗号去掉

开启web界面管理工具

```shell
rabbitmq-plugins enable rabbitmq_management  
service rabbitmq-server restart
```

切记开放端口:15672/5672

问题：

1、warning: rabbitmq-server-3.6.5-1.noarch.rpm: Header V4 RSA/SHA1 Signature, key ID 6026dfca: NOKEY
error: Failed dependencies:
socat is needed by rabbitmq-server-3.6.5-1.noarch

**原因**rabbitmq-server-3.6.5-1.noarch需要socat的组件的支持。

**解决方法**我们执行安装socat命令安装即可：