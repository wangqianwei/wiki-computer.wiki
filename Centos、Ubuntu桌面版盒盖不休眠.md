
在实际工作中，我们可能需要锁屏、盒盖等操作后，电脑不休眠而是仍然处于后台运行状态。Linux操作系统可以通过改/etc/systemd/logind.conf，并重启systemd-logind服务即可。Window/MacOS操作系统可以修改电源配置，详情自行百科。


#### 1、文件示例

`/etc/systemd/logind.conf`

```

#  This file is part of systemd.
#
#  systemd is free software; you can redistribute it and/or modify it
#  under the terms of the GNU Lesser General Public License as published by
#  the Free Software Foundation; either version 2.1 of the License, or
#  (at your option) any later version.
#
# Entries in this file show the compile time defaults.
# You can change settings by editing this file.
# Defaults can be restored by simply deleting this file.
#
# See logind.conf(5) for details.

[Login]
#NAutoVTs=6
#ReserveVT=6
#KillUserProcesses=no
#KillOnlyUsers=
#KillExcludeUsers=root
#InhibitDelayMaxSec=5
#HandlePowerKey=poweroff
#HandleSuspendKey=suspend
#HandleHibernateKey=hibernate
#HandleLidSwitch=suspend
#HandleLidSwitchExternalPower=suspend
#HandleLidSwitchDocked=ignore
#PowerKeyIgnoreInhibited=no
#SuspendKeyIgnoreInhibited=no
#HibernateKeyIgnoreInhibited=no
#LidSwitchIgnoreInhibited=yes
#HoldoffTimeoutSec=30s
#IdleAction=ignore
#IdleActionSec=30min
#RuntimeDirectorySize=10%
#RemoveIPC=yes
#InhibitorsMax=8192
#SessionsMax=8192
```

####  2、修改配置文件

`/etc/systemd/logind.conf`

```
#HandleLidSwitch=suspend #将文件中的这一行修改为如下信息
HandleLidSwitch=lock # lock/ignore都可以
```

#### 3、CentOS-重启服务

```
systemctl  restart systemd-logind
```

#### 4、Ubuntu-重启服务

```
restart systemd-logind
```