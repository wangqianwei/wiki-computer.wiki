#### 1、开启配置 iptables

> 默认值0是禁止ip转发，修改为1即开启ip转发功能。

```
[root@centos devil]# cat /proc/sys/net/ipv4/ip_forward     # 查询是否开启iptables
0                                                          # 0是禁止ip转发，修改为1即开启ip转发功能
[root@centos devil]# echo 1 >/proc/sys/net/ipv4/ip_forward # 开启iptables
[root@centos devil]# service iptables restart              # 重启服务
```

#### 2、转发

```
iptables -t nat -A PREROUTING -p tcp --dport 20041 -j DNAT --to-destination 10.208.255.225:20041
iptables -t nat -A POSTROUTING  -p tcp -d 10.208.255.225 --dport 20041  -j MASQUERADE
service iptables save  # 是配置生效
```

```
iptables -vL -t nat # 查看配置情况
```

#### 3、主机授权

```
其他一些配置情况
```