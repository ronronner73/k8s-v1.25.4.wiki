## 9.1 克隆kube-ovn仓库
由于当前只需要编译kube-ovn源代码并部署到集群上，并不需要对kube-ovn的代码进行修改和测试，所以直接将仓库克隆到k8s所在的虚拟机上
在master01节点操作
```
git clone --depth=1 https://github.com/kubeovn/kube-ovn.git
```
## 9.2 检查构建指南
## 9.3 安装依赖
```
yum install -y kernel-devel-$(uname -r) gcc elfutils-libelf-devel
```
## 9.4 构建kube-ovn
## 9.5 部署到Kubernetes集群