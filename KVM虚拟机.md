#### 1、环境搭建
##### 1.1 Centos 安装
```shell
yum -y install qemu-kvm libvirt virt-install bridge-utils # 安装程序
systemctl start libvirtd  # 启动
systemctl enable libvirtd # 开机自启动
```
##### 1.2 Ubuntu 安装
```shell
apt install -y qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils # 安装程序
systemctl start libvirtd  # 启动
systemctl enable libvirtd # 开机自启动
```
##### 1.3 相关
相关命令参数
```bash
virsh list                     # 查看在运行的虚拟机
virsh list --all               # 查看所有虚拟机
virsh console demo             # 查看所有虚拟机
virsh start demo               # 虚拟机开启（启动）：
virsh reboot demo              # 虚拟机重新启动
virsh shutdown demo            # 虚拟机关机
virsh destroy demo             # 强制关机（强制断电）
virsh suspend demo             # 暂停（挂起）KVM 虚拟机
virsh resume demo              # 恢复被挂起的 KVM 虚拟机
virsh define demo              # 通过配置文件定义虚拟机
virsh undefine demo            # 该方法只删除配置文件，磁盘文件未删除
virsh autostart demo           # 随物理机启动而启动（开机启动）
virsh autostart --disable demo # 取消标记为自动开始（取消开机启动）
```
相关工具
```bash
libvirt-client   # libvirt的客户端,最重要的功能之一就是在宿主机关机时可以通知虚拟机也关机  
gpxe-roms-qemu   # 虚拟机 iPXE 的启动固件,支持虚拟机从网络启动
libvirt-python   # libvirt 为 python 提供的 API
python-virtinst  # 一套 Python 的虚拟机安装工具
qemu-kvm         # KVM 在用户空间运行的程序
libvirt          # 用于管理虚拟机,它提供了一套虚拟机操作 API
virt-manager     # 基于 libvirt 的图像化虚拟机管理软件 
virt-viewer      # 显示虚拟机的控制台 Console
virt-top         # 类似于 top 命令,查看虚拟机的资源使用情况
virt-what        # 在虚拟机内部执行,查看虚拟机运行的虚拟化平台
qemu-img         # 用于操作虚拟机硬盘镜像的创建、查看和格式转化
qemu-kvm:        # 主要包含KVM内核模块和基于KVM重构后的QEMU模拟器. KVM模块作为整个虚拟化环境的核心工作在系统空间, 
                 # 负责CPU和内存的调度. QEMU作为模拟器工作在用户空间, 负责虚拟机I/O模拟. 
                 # 依赖包 quemu-img:  主要用来QEMU磁盘镜像的管理, 如新建一块磁盘镜像给虚拟机. 
libvirt:         # 提供Hypervisor和虚拟机管理的API. 
libvirt-client:  # KVM客户端命令行管理工具virsh, 负责虚拟机的启动、停止和管理等.
libvirt-daemon:  # libvirtd守护进, 作为客户端管理工具跟Hypervisor和虚拟机之间的桥梁.
libvirt-daemon-driver-xxx: # 从名字来看属于libvirtd服务的驱动文件, 
                           # 作为libvirtd服务跟Hypervisor不同对象(如qemu模拟器、网络、存储等)间的接口.
bridge-utils: # 网桥管理工具包, 负责桥接网络的创建、配置和管理等工作.
virt-install: # 创建和克隆虚拟机的命令行工具包.
virt-manager: # 图形界面的KVM管理工具.
```
---

#### 2、usb直通

虚拟机中使用usb设备

##### 2.1 pci直通

需改修改物理机启动配置，如果完全使用虚拟机代替物理机，可以这样使用，不然扩展性太差。

##### 2.2 追加直通
###### 2.2.1 添加`usb`直通配置

```xml
<controller type='usb' index='0' model='nec-xhci'>
  <alias name='usb'/>
</controller>
```

|参数|类型|说明|
|---|---|---|
|type||类型|
|index||`控制器的顺序，优先级0最高，多个控制器时需要指定，一般情况下controller只需要有一个即可`|
|model||`usb 1.0/1.1：piix3-uhci` <br/> `usb 2.0：ehci` <br/> `usb 1.0/1.1、2.0、3.0：nec-xhci`|

###### 2.2.2 使用`lsusb`查询设配信息
```
Bus 002 Device 070: ID 18d1:4ee7 Google Inc. 
------- ----------     ---- ---- -----------
   |        |            |    |        |
  总线    设备号      vendorId |       名字
                          productId 
```
示例
```bash
www@www-M219FN-2C:/$ lsusb 
Bus 001 Device 002: ID 8087:07e6 Intel Corp. 
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Bus 003 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 002 Device 070: ID 18d1:4ee7 Google Inc. 
Bus 002 Device 026: ID 2717:ff88  
Bus 002 Device 006: ID 05e3:0608 Genesys Logic, Inc. Hub
Bus 002 Device 067: ID 0951:1666 Kingston Technology DataTraveler G4
Bus 002 Device 078: ID 18d1:4ee7 Google Inc. 
Bus 002 Device 031: ID 046d:c077 Logitech, Inc. M105 Optical Mouse
Bus 002 Device 045: ID 413c:2113 Dell Computer Corp. 
Bus 002 Device 029: ID 2109:2813 VIA Labs, Inc. 
Bus 002 Device 028: ID 2109:2813 VIA Labs, Inc. 
Bus 002 Device 004: ID 05e3:0608 Genesys Logic, Inc. Hub
Bus 002 Device 010: ID 3344:0025 Leaguer Microelectronics (LME) 
Bus 002 Device 007: ID 0911:2188 Philips Speech Processing 
Bus 002 Device 005: ID 05af:0802 Jing-Mold Enterprise Co., Ltd 
Bus 002 Device 003: ID 05e3:0608 Genesys Logic, Inc. Hub
Bus 002 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
```

###### 2.2.3 编写`usb.xml`

```xml
<hostdev mode='subsystem' type='usb' managed='yes'>
    <source>
        <vendor id='0x152d' /><!-- 厂商ID -->
        <product id='0x0576' /><!-- 产品ID -->
        <address bus='4' device='3' /><!-- 总线和端口 -->
    </source>
</hostdev>
```

&#x1F534;
理论上 `vendor`、`product`以及`address`并不需要同时填写，只要有足够的信息确定某一个usb即可。
但是有可能出现直通设配的`vender`、`product`相同情况，所以最好一次把`vendor`、`product`以及`address`都完善，或者只完善`address`，避免不必要的问题。

###### 2.2.4 直通虚拟机

```bash
virsh attach-device demo ./usb.xml --persistent # 直通设配
virsh detach-device demo ./usb.xml              # 卸载设配 
```
&#x1F534;
如果后面跟随 `--persistent` 参数则表示永久连接，如果没有此参数则只连接到本次关闭虚拟机为止
 
###### 2.2.4 热插拔

使用到[`udev`](https://github.com/wangqianwei/wiki-computer/wiki/Unix%E7%B3%BB%E7%BB%9F#1udev)来实现，`usb`设配自动直通虚拟机。

&#x1F534;
实现的效果：当`usb`设备插入时自动执行`virsh attach-device`把设备直通到虚拟机，当`usb`设备拔出时自动执行`virsh detach-device`把直通设备从虚拟机中移除。

- a、规则文件编辑：

```bash
vim /etc/udev/rules.d/90-usb.rules # 在指定位置新建一个文件【文件名任意】
```
- b、`90-usb.rules` 文件内容如下：

&#x1F534;
`add`可能还没有生成相应的usb映射端口，可能导致绑定不上的情况，所以优先使用`bind`，`remove`和`unbind`有一些环境变量参数获取不到，需要根据实际情况调试。
```shell
# ACTION='add',SUBSYSTEM='usb',RUN+='/tmp/usb.sh'    # 添加事件 
# ACTION='remove',SUBSYSTEM='usb',RUN+='/tmp/usb.sh' # 移除事件 
ACTION='bind',SUBSYSTEM='usb',RUN+='/tmp/usb.sh'   # 绑定事件
ACTION='unbind',SUBSYSTEM='usb',RUN+='/tmp/usb.sh' # 解除绑定事件 
```

- c、`/tmp/usb.xml`、`/tmp/unusb.xml` 文件内容如下：

`/tmp/usb.xml` 直通`bind`时使用的模板
```xml
<hostdev mode='subsystem' type='usb' managed='yes'>
    <source>
        <vendor id='0xvendorid'/><!-- 开发商 -->
        <product id='0xproductid'/><!-- 型号ID -->
        <address bus='busnum' device='devnum' /><!-- 总线和端口 -->
    </source>
</hostdev>
```
`/tmp/unusb.xml`  直通`unbind`时使用的模板
```xml
<hostdev mode='subsystem' type='usb' managed='yes'>
    <source>
        <address bus='busnum' device='devnum' /><!-- 总线和端口 -->
    </source>
</hostdev>
```

- d、`/tmp/usb.sh` 文件内容如下：

```shell
#!/bin/bash
action=$ACTION # 动作
busnum=$BUSNUM # 总线
devnum=$DEVNUM # 端口
vendor=$ID_VENDOR # 开发商
vendorid=$ID_VENDOR_ID # 开发商ID
productid=$ID_MODEL_ID # 产品型号ID
echo $vendor $action $vendorid $productid $busnum $devnum >> /tmp/usb.log
if [ ${#busnum} != 0 ]; then
    devnum=$(echo -e $devnum | sed -r 's/0*//')             # 去掉字符串前面的所有0字符
    if [ $action == "bind" ]&&[ $vendor == 'Huiwei' ]; then
        sed "s/productid/${productid}/g;s/vendorid/${vendorid}/g;s/busnum/${busnum}/g;s/devnum/${devnum}/g" usb.xml > /tmp/usb.xml
        virsh attach-device demo /tmp/usb.xml  >> /tmp/usb.log 2>&1  # 动态添加设配
    elif [ $action == "unbind" ]; then
        sed "s/busnum/${busnum}/g;s/devnum/${devnum}/g" unusb.xml > /tmp/usb.xml
        virsh detach-device demo /tmp/usb.xml >> /tmp/usb.log 2>&1               # 动态移除设配
    fi
fi
```
- e、`/home/www/power`

```shell
#!/bin/bash
lsusb | grep "debug" | while read line
do
  echo $(date) $line >> /var/log/power.log
  eval `echo $line | awk '{ printf("Bus=%s;Prot=%s;DP=%s",$2,$4,$6) }'`
  echo $(date) ${Bus} ${Prot} ${DP} >> /var/log/power.log
  ACTION=add # 动作
  BUSNUM=${Bus} # 总线
  DEVNUM=${Prot:0:3} # 端口
  ID_VENDOR=Huawei # 开发商
  ID_VENDOR_ID=${DP:0:4} # 开发商ID
  ID_MODEL_ID=${DP:5} # 产品型号ID
  . /home/www/usb.sh
  echo $(date) $ACTION $BUSNUM $DEVNUM $ID_VENDOR $ID_VENDOR_ID $ID_MODEL_ID >> /var/log/power.log
done
```

- f、`/etc/systemd/system/power.service` 并设置为自启动 `systemctl enable power.service`

```shell
[Unit]
Description=开机自启动sub直通
After=libvirtd.service

[Service]
ExecStart=/home/www/power

[Install]
WantedBy=multi-user.target
```

参考：

- [USB设备直通](https://qkxu.github.io/2020/01/05/USB%E8%AE%BE%E5%A4%87%E7%9B%B4%E9%80%9A.html)
- [ubuntu 安装](https://phoenixnap.com/kb/ubuntu-install-kvm)
- [Centos 安装](https://www.jianshu.com/p/b2d1620e0bac)
---