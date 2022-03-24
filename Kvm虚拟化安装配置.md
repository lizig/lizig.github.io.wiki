
1、Kvm简介

KVM实际是Linux内核提供的虚拟化架构，可将内核直接充当hypervisor来使用。

KVM包含一个内核模块kvm.ko用来实现核心虚拟化功能，以及一个和处理器强相关的模块如kvm-amd.ko。KVM本身不实现任何模拟，仅仅是暴露了一个/dev/kvm接口，这个接口可被宿主机用来主要负责vCPU的创建，虚拟内存的地址空间分配，vCPU寄存器的读写以及vCPU的运行。有了KVM以后，guest os的CPU指令不用再经过QEMU来转译便可直接运行，大大提高了运行速度。但KVM的kvm.ko本身只提供了CPU和内存的虚拟化，所以它必须结合QEMU才能构成一个完整的虚拟化技术。

KVM实现了CPU和内存的虚拟化，但KVM并不能模拟其他设备，还必须有个运行在用户空间的工具才行。KVM的开发者选择了比较成熟的开源虚拟化软件QEMU来作为这个工具，QEMU模拟IO设备（网卡，磁盘等），对其进行了修改，最后形成了Qemu-KVM。

在Qemu-KVM中，KVM运行在内核空间，QEMU运行在用户空间，实际模拟创建、管理各种虚拟硬件，QEMU将KVM整合了进来，通过/ioctl 调用 /dev/kvm，从而将CPU指令的部分交给内核模块来做，KVM实现了CPU和内存的虚拟化，但KVM不能虚拟其他硬件设备，因此QEMU还有模拟IO设备（磁盘，网卡，显卡等）的作用，KVM加上QEMU后就是完整意义上的服务器虚拟化。

2、安装

`yum -y install qemu* libvirt* virt-install`

安装virt-manager工具: yum install -y virt-manager

3、创建qemu-kvm软链接

`ln -sv /usr/libexec/qemu-kvm /usr/bin/`

4、检验QEMU版本

`qemu-img --version`

5、安装edk2

`wget https://www.kraxel.org/repos/firmware.repo -O /etc/yum.repos.d/firmware.repo`
`yum -y install edk2.git-aarch64`

6、关闭selinux

执行setenforce 0命令，临时关闭selinux。
（建议永久关闭SElinux）

永久关闭：

`[root@localhost ~]# vim /etc/sysconfig/selinux`
`SELINUX=enforcing 改为 SELINUX=disabled`

7、关闭防火墙（firewalld）

`systemctl status firewalld        #查看防火墙状态`
`systemctl stop firewalld         #关闭防火墙`
`systemctl disable firewalld      #关闭防火墙的开机自启`


8、验证环境

8.1、 执行service libvirtd restart命令，重启libvirt服务。

`[root@localhost ~]# service libvirtd restart`
`Redirecting to /bin/systemctl restart libvirtd.service`

8.2、执行virsh version命令，查看版本信息。

`[root@localhost ~]# virsh version `
`根据库编译：libvirt 6.2.0`
`使用库：libvirt 6.2.0`
`使用的 API: QEMU 6.2.0`
`运行管理程序: QEMU 4.1.0`


9、配置网络

9.1、查看网桥信息 

`brctl show`

9.2、停止NetworkManager服务，防止后面修改的配置被意外生效。

`systemctl stop NetworkManager`

9.3、创建网桥文件

`vi /etc/sysconfig/network-scripts/ifcfg-br0`

填写如下内容，IP自己根据自己的环境配置
`DEVICE=br0`

`ONBOOT=yes`

`TYPE=Bridge`

`NM_CONTROLLED=yes`

`BOOTPROTO=static`

`IPADDR=192.168.xxx.xxx`

`NETMASK=255.255.255.0`

`GATEWAY=192.168.xxx.xxx`

`DNS1=xxx.xxx.xxx.xxx`

`STP=on`

`DELAY=0.0`

9.4、修改网卡文件

先使用ip a查看已经配置好的网口，再对此网口编辑，编辑内容如下：

先备份网卡配置文件

`mv /etc/sysconfig/network-scripts/ifcfg-enp3s0 /home/`

编辑网卡文件

`vi /etc/sysconfig/network-scripts/ifcfg-enp3s0`

编辑内容如下：

`HWADDR=mac（网卡的mac地址，可使用ip a查看）`

`DEVICE=enp3s0`

`TYPE=Ethernet`

`ONBOOT=yes`

`NM_CONTROLLED=yes`

`BRIDGE=br0`

重启网卡

`systemctl restart network`

10、配置虚拟机

10.1、启动libvertd服务并设置开机自启

`systemctl start libvirtd`

`systemctl enable libvirtd`

10.2、创建存储池

创建存储池目录，配置目录权限

`mkdir -p /home/kvm/images`

`chown root:root /home/kvm/images`

`chmod 755 /home/kvm/images`

定义一个存储池并绑定目录，建立基于文件夹的存储池、激活、设置开机启动

`virsh pool-define-as StoragePool --type dir --target /home/kvm/images`

`virsh pool-build StoragePool`

`virsh pool-start StoragePool`

`virsh pool-autostart StoragePool`

查看存储池信息

`virsh pool-info StoragePool`

`virsh pool-list`

10.3、创建虚拟机磁盘空间

创建卷：创建名称为kylin01.img，所在存储池为StoragePool，容量为50G，初始分配1G，文件格式类型为qcow2，硬盘文件的格式必须为qcow2格式。

`virsh vol-create-as --pool StoragePool  -name  kylin01.img --capacity 100G --allocation 1G --format qcow2`
查看卷信息

`virsh vol-info /home/kvm/images/1.img`

10.4、创建虚拟机

创建虚拟机vm1，虚拟机分配4个CPU、8G内存，使用kylin01.img作为磁盘空间，将iso文件拷贝/xxx（非/root）路径下，安装kylin系统,最后一行是配置vnc和console

`virt-install --name=kylin1 --vcpus=4 --ram=8192  --disk path=/home/kvm/images/kylin01.img,format=qcow2,size=50,bus=virtio --cdrom /ISO/Kylin-Server-10-SP1-Release-Build04-20200711-arm64.iso --network bridge=br0,model=virtio --force  --autostart --graphics vnc,listen=0.0.0.0 --noautoconsole`
10.5、安装虚拟机的系统
1、使用命令查看相关端口号，命令如下：
ps -ef |grep 虚拟机名称         ：主要是为了找到进程id
netstat -tpl | grep  进程id   列出vnc链接端口
使用vnc直接连接，链接格式为：宿主机IP:vnc端口号

参考连接：https://support.huaweicloud.com/instg-kunpengcpfs/kunpengkvm_03_0010.html
10.6、克隆虚拟机

参考链接：https://support.huaweicloud.com/instg-kunpengcpfs/kunpengkvm_03_0012.html

10.7、删除kvm虚拟机

linux系统下如何彻底删除清理kvm虚拟机。比如我们创建了一个linux65虚拟机，现在不用了，想要删除下，下边简单说下步骤：  
 
停止主机：virsh destroy  linux65 

删除主机定义：virsh undefine  linux65 

删除KVM虚拟机文件： rm -f /home/vps/linux65.img   

当然，也可以自己写一个脚本去删除，比如delete_kvmhost.sh 避免每次手工删除麻烦。

本文来自：IT运维空间，原地址：www.94ip.comhttps://www.94ip.com/post/357.html

删除虚拟机脚本，内容如下：

`#!/bin/bash`

`#author 21yunwei`

`#delete KVM host completely`

`read -p "please input host that you want to delete:" $host`

`virsh destroy $host`

`virsh undefine $host`

`rm -f /home/vps/linux65/$host.img `

`echo -e "KVM host list is:\n `virsh list --all`"`

10.8：添加光驱
使用命令（virsh edit 虚拟机名称）
找到光驱所在配置文件位置
添加以下没有的字段，然后保存退出，代码如下：

`<disk type='file' device='cdrom'>`

      `<driver name='qemu' type='raw'/>`

      `<source file='需要加载的文件的绝对路径加上文件名称'/>`

      `<target dev='sda' bus='scsi'/>`

      `<readonly/>`

      `<address type='drive' controller='0' bus='0' target='0' unit='0'/>`

`</disk>`

设置开启使用光盘启动：

在该位置（`<nvram>/var/lib/libvirt/qemu/nvram/wangwei_VARS.fd</nvram>`）下

添加代码  `<boot dev='cdrom'/>`

然后保存退出，重启虚拟机，即可进入光盘文件

10.9：设置虚拟机开机自启或禁用开机自启

开机自启：virsh autostart 虚拟机名称

关闭开机自启：virsh autostart --disable 虚拟机名称

11、部署vnc，方便系统安装

参考文档连接：

http://digitalchina.com/show-55-88-1.html#KVM_2_8

https://support.huaweicloud.com/instg-kunpengcpfs/kunpengkvm_03_0004.html

按 ctrl+] 组合键退出virsh console

1、打开监听

`vi /etc/libvirt/qemu.conf`

`vnc_listen = "0.0.0.0`

2、重启进程

`service libvirtd restart`

3、对于已经开启的虚拟机需要关闭再开机一下，另外最好指定虚拟机的端口，不然不知道连接的是哪一台虚拟机

`# virsh edit kvm01`

    <input type='tablet' bus='usb'>
      <address type='usb' bus='0' port='1'/>
    </input>
    <input type='keyboard' bus='usb'>
      <address type='usb' bus='0' port='2'/>
    </input>
    <graphics type='vnc' port='-1' autoport='yes' listen='0.0.0.0'>
      <listen type='address' address='0.0.0.0'/>
    </graphics>



