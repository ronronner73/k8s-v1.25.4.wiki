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



**# 别的方法：**
## 准备工作（所有节点）：
打开 kubelet 的 systemd 服务文件：
```sudo vi /usr/lib/systemd/system/kubelet.service```
找到ExecStart行，该行包含kubelet的启动命令。
在ExecStart行中添加所需的参数。确保参数与现有的命令选项以及其他参数之间用空格分隔。
```
[Unit]
Documentation=https://github.com/kubernetes/kubernetes
After=containerd.service
Requires=containerd.service

[Service]
ExecStart=/usr/local/bin/kubelet \
    --bootstrap-kubeconfig=/etc/kubernetes/bootstrap-kubelet.kubeconfig  \
    --kubeconfig=/etc/kubernetes/kubelet.kubeconfig \
    --config=/etc/kubernetes/kubelet-conf.yml \
    --container-runtime-endpoint=unix:///run/containerd/containerd.sock \
    --network-plugin=cni \
    --cni-bin-dir=/opt/cni/bin \
    --cni-conf-dir=/etc/cni/net.d \
    --feature-gates=IPv6DualStack=true
    # --container-runtime=remote
    # --runtime-request-timeout=15m
    # --cgroup-driver=systemd

[Install]
WantedBy=multi-user.target
```
重新加载并启动服务
```
sudo systemctl daemon-reload
sudo systemctl restart kubelet```

确保没有安装或删除其他CNI，检查.config文件中是否仍然存在任何配置文件/etc/cni/net.d/
```cd /etc/cni/net.d/
rm 10-containerd-net.conflist
#rm: remove regular file ‘10-containerd-net.conflist’? y```
