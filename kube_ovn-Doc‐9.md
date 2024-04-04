## 9.1 克隆kube-ovn仓库
由于当前只需要编译kube-ovn源代码并部署到集群上，并不需要对kube-ovn的代码进行修改和测试，所以直接将仓库克隆到k8s所在的虚拟机上
在master01节点操作
```
sudo yum install git -y #安装git
git clone https://github.com/kubeovn/kube-ovn.git
```
```
使用NTP服务自动同步时间
```
yum install ntp -y
systemctl start ntpd
systemctl enable ntpd
```

yum install -y kernel-devel-$(uname -r) gcc elfutils-libelf-devel
```



**# Helm安装：**
## master01
### 查看查看节点 IP 地址
```
kubectl get node -o wide
#示例
: <<'END'
NAME       STATUS   ROLES    AGE   VERSION   INTERNAL-IP     EXTERNAL-IP   OS-IMAGE                KERNEL-VERSION                CONTAINER-RUNTIME
master01   Ready    <none>   79d   v1.25.4   192.168.56.50   <none>        CentOS Linux 7 (Core)   5.4.266-1.el7.elrepo.x86_64   containerd://1.6.8
master02   Ready    <none>   79d   v1.25.4   192.168.56.51   <none>        CentOS Linux 7 (Core)   5.4.266-1.el7.elrepo.x86_64   containerd://1.6.8
node01     Ready    <none>   79d   v1.25.4   192.168.56.52   <none>        CentOS Linux 7 (Core)   5.4.266-1.el7.elrepo.x86_64   containerd://1.6.8
node02     Ready    <none>   79d   v1.25.4   192.168.56.53   <none>        CentOS Linux 7 (Core)   5.4.266-1.el7.elrepo.x86_64   containerd://1.6.8
END
```

