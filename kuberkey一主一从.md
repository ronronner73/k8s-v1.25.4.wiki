## masterip：192.168.56.52 nodeip:192.168.56.53


## 设置主机名
```
hostnamectl set-hostname k8s-kubeovn-master
hostnamectl set-hostname k8s-kubeovn-node
```
## 配置yum源并安装必备工具
```
# 对于 CentOS 7
sudo sed -e 's|^mirrorlist=|#mirrorlist=|g' \
         -e 's|^#baseurl=http://mirror.centos.org/centos|baseurl=https://mirrors.tuna.tsinghua.edu.cn/centos|g' \
         -i.bak \
         /etc/yum.repos.d/CentOS-*.repo
# 对于 CentOS 7
yum update -y && yum -y install  wget psmisc vim net-tools nfs-utils telnet yum-utils device-mapper-persistent-data lvm2 git tar curl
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

### 1.9 进行时间同步

```shell
yum -y install ntpdate
crontab -e 
#以下编辑进去
0 */1 * * * ntpdate time1.aliyun.com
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
export IP="192.168.56.52 192.168.56.53"
export SSHPASS=kloie777
for HOST in $IP;do
     sshpass -e ssh-copy-id -o StrictHostKeyChecking=no $HOST
done

# 测试免密
ssh root@192.168.56.52
ssh root@192.168.56.53
```
### 1.12 升级内核

```shell
#检查当前版本内核
uname -r

#添加ELRepo源
sudo rpm --import https://www.elrepo.org/RPM-GPG-KEY-elrepo.org
sudo rpm -Uvh https://www.elrepo.org/elrepo-release-7.0-4.el7.elrepo.noarch.rpm

#查看所有的内核版本
yum --disablerepo="*" --enablerepo="elrepo-kernel" list available
```
安装指定内核(我安装的lt版本）
```shell
yum --enablerepo=elrepo-kernel install kernel-lt-devel kernel-lt -y
```
设置默认内核，删除旧内核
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


