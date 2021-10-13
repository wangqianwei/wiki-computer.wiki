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

#### shell

$(command) 

可以将执行结果作为输入参数

---

#### eval 

1、先执行替换命令，并执行命令
2、在执行响应的命令

---

#### source/.

- source 命令是 bash shell 的内置命令，从 C Shell 而来。
- source 命令的另一种写法是点符号，用法和 source 相同，从Bourne Shell而来。
- source 命令可以强行让一个脚本去立即影响当前的环境。
- source 命令会强制执行脚本中的全部命令,而忽略文件的权限。
- source 命令通常用于重新执行刚修改的初始化文件，如 .bash_profile 和 .profile 等等。
- source 命令可以影响执行脚本的父shell的环境，而 export 则只能影响其子shell的环境。

- 参考 
[https://www.cnblogs.com/mxp-neu/articles/8143620.html](https://www.cnblogs.com/mxp-neu/articles/8143620.html)

--
#### systemd service 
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