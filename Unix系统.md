#### 1、udev
一些高级用法
udevadm 是udev的管理工具

udevadm test -a add 驱动设配的路径 #测试udev事件

udevadm monitor                   # 实时监控设备的情况

参考
- [http://blog.levi-g.info/writing-udev-rules.html](http://blog.levi-g.info/writing-udev-rules.html)
- [https://www.sites.google.com/site/itmyshare/system-admin-tips-and-tools/udevadm---useage-examples](https://www.sites.google.com/site/itmyshare/system-admin-tips-and-tools/udevadm---useage-examples)
- [https://wiki.archlinux.org/title/udev](https://wiki.archlinux.org/title/udev)

----

#### 2、shell

$(command) 等效于 \`command\`

可以将执行结果作为输入参数
```
#!/bin/bash
# a.sh 示例文件
echo "date:"`date +"%Y-%m-%d %H:%M:%S"`
echo "date:$(date +"%Y-%m-%d %H:%M:%S")"
```
示例
```
[root@1a9aa29ac6ee tmp]# sh a.sh
date:2021-10-16 09:06:50
date:2021-10-16 09:06:50
[root@1a9aa29ac6ee tmp]# 
```
---

eval 

1、先执行替换命令，并执行命令
2、在执行响应的命令

```
#!/bin/bash
# a.sh 示例文件
msg="Hello World"
command="echo $msg"
eval $command # 等效于 echo $msg，实际输出的是Hello World
```
示例：
```
[root@1a9aa29ac6ee tmp]# sh a.sh
Hello World                      # eval $command 等效于 echo $msg
[root@1a9aa29ac6ee tmp]#
```

---

#### 3、sh exec source

sh
产生一个新的shell进程来执行脚本，执行完毕回到当前进程

执行示例：

```
sh a.sh 或者 ./a.sh # 这两种执行方式等效
``` 
示例：

```
#!/bin/bash
# a.sh 示例文件
echo -e "Hello World!"
```

```
[root@1a9aa29ac6ee tmp]# sh a.sh
Hello World!                     # 
[root@1a9aa29ac6ee tmp]#
```
```
[root@1a9aa29ac6ee tmp]# ./a.sh
Hello World!                     # 
[root@1a9aa29ac6ee tmp]#
```
---

exec

在当前进程中执行，执行完毕退出当前进程

执行示例：

```
exec a.sh
```
示例：

```
#!/bin/bash
# a.sh 示例文件
exec echo -e "Hello World!"
exec echo -e "End"
```
```
[root@1a9aa29ac6ee tmp]# sh a.sh
Hello World!                     # End 信息没有输出，因为exec执行完退出了当前进程
[root@1a9aa29ac6ee tmp]#
```

---
source 或者 . 

- source 命令是 bash shell 的内置命令，从 C Shell 而来。
- source 命令的另一种写法是点符号，用法和 source 相同，从Bourne Shell而来。
- source 命令可以强行让一个脚本去立即影响当前的环境。
- source 命令会强制执行脚本中的全部命令,而忽略文件的权限。
- source 命令通常用于重新执行刚修改的初始化文件，如 .bash_profile 和 .profile 等等。
- source 命令可以影响执行脚本的父shell的环境，而 export 则只能影响其子shell的环境。

在当前进程中执行，执行完毕回到当前进程

执行示例：

```
source a.sh 或者 . a.sh 
```
示例：
```
#!/bin/bash
# a.sh 示例文件
msg="source example"
echo a.sh: ${msg}
```

```
#!/bin/bash
# b.sh 示例文件
echo b.sh: ${msg}
```
```
#!/bin/bash
# main.sh 示例文件
source ./a.sh
source ./b.sh
```
```
[root@1a9aa29ac6ee tmp]# sh main.sh
a.sh: source example                  # a.sh文件定义了变量msg 
b.sh: source example                  # b.sh文件中直接使用了a.sh文件中定义的变量msg
[root@1a9aa29ac6ee tmp]#
```
---

NOTE：
如果脚本都是在一个进程中来执行，那么各个脚本中设置的变量（环境变量，自定义变量），在当前进程中都是有效的并且可以相互调用

- 参考 
[https://www.cnblogs.com/mxp-neu/articles/8143620.html](https://www.cnblogs.com/mxp-neu/articles/8143620.html)

---
#### 4、systemd service 
文件示例（demo.service）：

```
[Unit]
Description=
After=
Before=
Wants=
Requires=

[Service]
Type=
ExecStart=
ExecReload=
ExecStop=
ExecStartPre=
ExecStartPost=
ExecStopPost=

[Install]
WantedBy=
```

`[Unit]`
|字段|说明|备注|示例|
|---|---|---|---|
|Description||||
|After||||
|Before||||
|Wants||||
|Requires||||

---

`[Service]`
|字段|说明|备注|示例|
|---|---|---|---|
|Type||||
|ExecStart||||
|ExecReload||||
|ExecStop||||
|ExecStartPre||||
|ExecStartPost||||
|ExecStopPost||||

`Type`
|字段|说明|备注|示例|
|---|---|---|---|
|Type||||
|ExecStart||||
|ExecReload||||
|ExecStop||||
|ExecStartPre||||
|ExecStartPost||||
|ExecStopPost||||
---

`[Install]`
|字段|说明|备注|示例|
|---|---|---|---|
|WantedBy||||
|After||||
|Before||||
|Wants||||
|Requires||||

---

参考
- [https://www.freedesktop.org/software/systemd/man/systemd.unit.html](https://www.freedesktop.org/software/systemd/man/systemd.unit.html)
- [https://blog.csdn.net/study_in/article/details/107753172](https://blog.csdn.net/study_in/article/details/107753172)
--

#### 5、IO多路复用

同步:只有一条任务线必须顺序执行
异步:有两条以上的任务线并行,相互间有关联,但不影响各自的执行


阻塞:需要等待(需要等待一个任务完整的执行完毕,这个过程中不能有其他的操作)
非阻塞:不需要等待()

[https://www.cnblogs.com/yanguhung/p/10145755.html](https://www.cnblogs.com/yanguhung/p/10145755.html)

---