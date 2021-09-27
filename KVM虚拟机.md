#### 1、环境搭建

---

#### 2、usb直通

虚拟机中使用对接的usb设备

##### 2.1 pci直通

需改修改物理机启动配置，如果完全使用虚拟机代替物理机，可以这样使用，不然扩展性太差。

##### 2.2 追加直通
###### 2.2.1 添加`usb`直通配置

```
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
```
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

```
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

```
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

```
vim /etc/udev/rules.d/90-usb.rules # 在指定位置新建一个文件【文件名任意】
```
- b、`90-usb.rules` 文件内容如下：

&#x1F534;
`add`可能还没有生成相应的usb映射端口，可能导致绑定不上的情况，所以优先使用`bind`，`remove`和`unbind`有一些环境变量参数获取不到，需要根据实际情况调试。
```
# ACTION='add',SUBSYSTEM='usb',RUN+='/tmp/usb.sh'    # 添加事件 
# ACTION='remove',SUBSYSTEM='usb',RUN+='/tmp/usb.sh' # 移除事件 
ACTION='bind',SUBSYSTEM='usb',RUN+='/tmp/usb.sh'   # 绑定事件
ACTION='unbind',SUBSYSTEM='usb',RUN+='/tmp/usb.sh' # 解除绑定事件 
```

- c、`/tmp/usb.xml` 文件内容如下：

```
<hostdev mode='subsystem' type='usb' managed='yes'>
    <source>
        <vendor id='0xvendorid'/><!-- 开发商 -->
        <product id='0xproductid'/><!-- 型号ID -->
        <address bus='busnum' device='devnum' /><!-- 总线和端口 -->
    </source>
</hostdev>
```
`/tmp/unusb.xml`
```
<hostdev mode='subsystem' type='usb' managed='yes'>
    <source>
        <address bus='busnum' device='devnum' /><!-- 总线和端口 -->
    </source>
</hostdev>
```

- d、`/tmp/usb.sh` 文件内容如下：

```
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
        virsh attach-device demo /tmp/usb.xml --persistent >> /tmp/usb.log 2>&1  # 动态添加设配
    elif [ $action == "unbind" ]; then
        sed "s/busnum/${busnum}/g;s/devnum/${devnum}/g" unusb.xml > /tmp/usb.xml
        virsh detach-device demo /tmp/usb.xml >> /tmp/usb.log 2>&1               # 动态移除设配
    fi
fi
```

参考：

- [https://qkxu.github.io/2020/01/05/USB%E8%AE%BE%E5%A4%87%E7%9B%B4%E9%80%9A.html](https://qkxu.github.io/2020/01/05/USB%E8%AE%BE%E5%A4%87%E7%9B%B4%E9%80%9A.html)

---