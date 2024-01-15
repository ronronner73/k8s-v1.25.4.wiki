Welcome to the k8s-v1.25.4 wiki!

# 1 Environment

| 主机名称 | IP    | 说明       | 软件                                                         |
| -------- | --------- | ---------- | ------------------------------------------------------------ |
| master01 | 192.168.56.50 | master节点 |              |
| master02 | 192.168.56.51 | master节点 |             |
| node01   | 192.168.56.52 | node节点   |                        |
| node02   | 192.168.56.53 | node节点   |                         |

| 软件                                                         | 版本            |
| :----------------------------------------------------------- | :-------------- |
| kernel lt                                                    | 5.4.265-1.el7.elrepo.x86_64           |
| CentOS 7                                                     | v8、 v7、Ubuntu |
| kube-apiserver、kube-controller-manager、kube-scheduler、kubelet、kube-proxy | v1.25.4         |
| etcd                                                         | v3.5.6          |
| containerd                                                   | v1.6.10         |
| cfssl                                                        | v1.6.3          |
| cni                                                          | v1.2.0          |
| crictl                                                       | v1.26.1         |

**网段**

物理主机：192.168.56.0/24

service：10.96.0.0/12

pod：172.16.0.0/12

## 1.1 k8s基础系统环境配置

### 1.2 配置IP
???

### 1.3 设置主机名（每一台单独设置）

```shell
hostnamectl set-hostname master01
hostnamectl set-hostname master02
hostnamectl set-hostname node01
hostnamectl set-hostname node02
```

### 1.4 配置yum源

```shell
cd  /etc/yum.repos.d/
mv CentOS-Base.repo CentOS-Base.repo.bak
curl -Lo CentOS-Base.repo http://mirrors.aliyun.com/repo/Centos-7.repo
yum clean all
yum makecache
yum update
yum upgrade
```
### 1.5 安装必备工具

```shell
# 对于 CentOS 7
yum update -y && yum -y install  wget psmisc vim net-tools nfs-utils telnet yum-utils device-mapper-persistent-data lvm2 git tar curl
```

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
yum install -y sshpass
ssh-keygen -f /root/.ssh/id_rsa -P ''
export IP="192.168.56.50 192.168.56.51 192.168.56.52 192.168.56.53"
export SSHPASS=123123
for HOST in $IP;do
     sshpass -e ssh-copy-id -o StrictHostKeyChecking=no $HOST
done

# 测试免密
ssh root@192.168.56.50
ssh root@192.168.56.51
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

### 1.13 安装ipvsadm

```shell

sudo yum install ipvsadm -y



