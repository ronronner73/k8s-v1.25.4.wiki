## masterip：10.10.6.240 nodeip:10.10.6.241


## 设置主机名
```
hostnamectl set-hostname k8s-master
hostnamectl set-hostname k8s-node
```
## 配置yum源并安装必备工具
```
# 对于 CentOS 8
sudo sed -e 's|^mirrorlist=|#mirrorlist=|g' \
         -e 's|^#baseurl=http://mirror.centos.org/$contentdir|baseurl=https://mirrors.tuna.tsinghua.edu.cn/centos|g' \
         -i.bak \
         /etc/yum.repos.d/CentOS-*.repo

# 对于 CentOS 8
yum update -y && yum -y install wget psmisc vim net-tools nfs-utils telnet yum-utils device-mapper-persistent-data lvm2 git network-scripts tar curl

```
## 以下跟另一个同样的步骤

### 1.6 关闭防火墙

```shell
systemctl disable --now firewalld
```

### 1.7 关闭SELinux

```shell
setenforce 0
sed -i 's#SELINUX=enforcing#SELINUX=disabled#g' /etc/selinux/config
```

### 1.8 关闭交换分区

```shell
sed -ri 's/.*swap.*/#&/' /etc/fstab
swapoff -a && sysctl -w vm.swappiness=0

cat /etc/fstab
# /dev/mapper/centos-swap swap                    swap    defaults        0 0
```

### 1.9 进行网络配置和时间同步

```
#网络配置
cat > /etc/NetworkManager/conf.d/calico.conf << EOF 
[keyfile]
unmanaged-devices=interface-name:cali*;interface-name:tunl*
EOF
systemctl restart NetworkManager

#时间同步服务端（master）

yum install chrony -y
cat > /etc/chrony.conf << EOF 
pool ntp.aliyun.com iburst
driftfile /var/lib/chrony/drift
makestep 1.0 3
rtcsync
allow 10.10.6.0/24
local stratum 10
keyfile /etc/chrony.keys
leapsectz right/UTC
logdir /var/log/chrony
EOF

systemctl restart chronyd ; systemctl enable chronyd

#时间同步客户端（node）

yum install chrony -y
cat > /etc/chrony.conf << EOF 
pool 10.10.6.240 iburst
driftfile /var/lib/chrony/drift
makestep 1.0 3
rtcsync
keyfile /etc/chrony.keys
leapsectz right/UTC
logdir /var/log/chrony
EOF

systemctl restart chronyd ; systemctl enable chronyd
```

### 1.10 配置ulimit

```shell
ulimit -SHn 65535
cat >> /etc/security/limits.conf <<EOF
* soft nofile 655360
* hard nofile 131072
* soft nproc 655350
* hard nproc 655350
* seft memlock unlimited
* hard memlock unlimitedd
EOF
```

### 1.11 配置免密登录

```shell
#SSHPASS后面写你自己的密码
yum install -y sshpass
ssh-keygen -f /root/.ssh/id_rsa -P ''
export IP="10.10.6.240 10.10.6.241"
export SSHPASS=cnic1204
for HOST in $IP;do
     sshpass -e ssh-copy-id -o StrictHostKeyChecking=no $HOST
done

# 测试免密
ssh root@10.10.6.240
ssh root@10.10.6.241
```
### 1.12 升级内核

```shell
#检查当前版本内核
uname -r

# 为 RHEL-8或 CentOS-8配置源
yum install https://www.elrepo.org/elrepo-release-8.el8.elrepo.noarch.rpm -y 
sed -i "s@mirrorlist@#mirrorlist@g" /etc/yum.repos.d/elrepo.repo 
sed -i "s@elrepo.org/linux@mirrors.tuna.tsinghua.edu.cn/elrepo@g" /etc/yum.repos.d/elrepo.repo 

# 查看可用安装包
yum  --disablerepo="*"  --enablerepo="elrepo-kernel"  list  available
```
安装指定内核(我安装的lt版本）
```shell
yum --enablerepo=elrepo-kernel install kernel-lt-devel kernel-lt -y
```
设置默认内核，删除旧内核
```
#新方式
# 查看已安装那些内核
rpm -qa | grep kernel

# 查看默认内核
grubby --default-kernel

# 若不是最新的使用命令设置
grubby --set-default $(ls /boot/vmlinuz-* | grep elrepo)

# 重启生效
reboot

```

```shell
#查看所有内核
sudo awk -F\' '$1=="menuentry " {print i++ " : " $2}' /etc/grub2.cfg
#设置 grub
sudo grub2-set-default 0

# *** 编辑 /etc/default/grub 文件 ***
# *** 设置 GRUB_DEFAULT=0 ***

#更新grub
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
#重启
sudo reboot

#删除旧内核
rpm -qa | grep kernel
#yum remove ***
# ***部分填写内核全名 
```
### 1.13 安装ipvsadm

```shell
yum install ipvsadm ipset sysstat conntrack libseccomp -y
cat >> /etc/modules-load.d/ipvs.conf <<EOF 
ip_vs
ip_vs_rr
ip_vs_wrr
ip_vs_sh
nf_conntrack
ip_tables
ip_set
xt_set
ipt_set
ipt_rpfilter
ipt_REJECT
ipip
EOF

systemctl restart systemd-modules-load.service

lsmod | grep -e ip_vs -e nf_conntrack
```

保存文件后，重启系统或使用以下命令加载模块
```shell
lsmod |grep ip_vs
```

### 1.14 修改内核参数
```shell
cat <<EOF > /etc/sysctl.d/k8s.conf
net.ipv4.ip_forward = 1
net.bridge.bridge-nf-call-iptables = 1
fs.may_detach_mounts = 1
vm.overcommit_memory=1
vm.panic_on_oom=0
fs.inotify.max_user_watches=89100
fs.file-max=52706963
fs.nr_open=52706963
net.netfilter.nf_conntrack_max=2310720

net.ipv4.tcp_keepalive_time = 600
net.ipv4.tcp_keepalive_probes = 3
net.ipv4.tcp_keepalive_intvl =15
net.ipv4.tcp_max_tw_buckets = 36000
net.ipv4.tcp_tw_reuse = 1
net.ipv4.tcp_max_orphans = 327680
net.ipv4.tcp_orphan_retries = 3
net.ipv4.tcp_syncookies = 1
net.ipv4.tcp_max_syn_backlog = 16384
net.ipv4.ip_conntrack_max = 65536
net.ipv4.tcp_max_syn_backlog = 16384
net.ipv4.tcp_timestamps = 0
net.core.somaxconn = 16384

net.ipv6.conf.all.disable_ipv6 = 0
net.ipv6.conf.default.disable_ipv6 = 0
net.ipv6.conf.lo.disable_ipv6 = 0
net.ipv6.conf.all.forwarding = 1
EOF

sysctl --system
```

### 1.15 所有节点配置hosts本地解析

```shell
cat > /etc/hosts <<EOF
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6

10.10.6.240 k8s-master
10.10.6.241 k8s-node
EOF
```

## 安装Kubesphere
```
#安装依赖项
sudo yum install -y socat
sudo yum install -y conntrack-tools

#下载kubeKey（后续只在Master节点上进行）
export KKZONE=cn
curl -sfL https://get-kk.kubesphere.io | VERSION=v3.0.10 sh -

chmod +x kk

#安装配置文件 采用v1.23.10版本的Kubernetes，以及最新版的KubeSphere
./kk create config --with-kubernetes v1.23.10 --with-kubesphere

#对创建的默认文件 config-sample.yaml 进行修改
#主机
/* hosts:
  - {name: k8s-master, address: 10.10.6.240, internalAddress: 10.10.6.240, user: root, password: "cnic1204"}
  - {name: k8s-node, address: 10.10.6.241, internalAddress: 10.10.6.241, user: root, password: "cnic1204" }
  roleGroups:
    etcd:
    - k8s-master
    control-plane:
    - k8s-master
    worker:
    - k8s-node */
#CNI 更改plugin
/* network:
    plugin: kubeovn
    kubePodsCIDR: 10.233.64.0/18
    kubeServiceCIDR: 10.233.0.0/18
    ## multus support. https://github.com/k8snetworkplumbingwg/multus-cni
    multusCNI:
      enabled: false
*/

#创建集群 等待时间较长
./kk create cluster -f config-sample.yaml

#登录验证安装

```




