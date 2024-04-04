# Helm安装：
## master01
### 查看查看节点 IP 地址
```
kubectl get node -o wide

#示例
NAME       STATUS   ROLES    AGE   VERSION   INTERNAL-IP     EXTERNAL-IP   OS-IMAGE                KERNEL-VERSION                CONTAINER-RUNTIME
master01   Ready    <none>   79d   v1.25.4   192.168.56.50   <none>        CentOS Linux 7 (Core)   5.4.266-1.el7.elrepo.x86_64   containerd://1.6.8
master02   Ready    <none>   79d   v1.25.4   192.168.56.51   <none>        CentOS Linux 7 (Core)   5.4.266-1.el7.elrepo.x86_64   containerd://1.6.8
node01     Ready    <none>   79d   v1.25.4   192.168.56.52   <none>        CentOS Linux 7 (Core)   5.4.266-1.el7.elrepo.x86_64   containerd://1.6.8
node02     Ready    <none>   79d   v1.25.4   192.168.56.53   <none>        CentOS Linux 7 (Core)   5.4.266-1.el7.elrepo.x86_64   containerd://1.6.8
```
### 去掉集群 master 节点污点
```
#检查
kubectl describe node master01 | grep Taints
#如果存在则移除
kubectl taint nodes master01 <污点名>
```
### 给所有master节点添加 label
```
kubectl label node master01 kube-ovn/role=master
```
### 添加 Helm Repo 信息
```
helm repo add kubeovn https://kubeovn.github.io/kube-ovn/
#"kubeovn" has been added to your repositories
helm repo list
helm search repo kubeovn
```
### 执行 helm install 安装 Kube-OVN
```
#高可用安装
helm install kube-ovn kubeovn/kube-ovn --set "MASTER_NODES=192.168.56.50\,192.168.56.51" --set "replicaCount=2"
#一般建议奇数个（例如3）master节点，replicaCount可更改为3

#检查是否成功
kubectl get pods -n kube-system

#示例
NAME                                  READY   STATUS    RESTARTS        AGE
kube-ovn-cni-5gk7b                    1/1     Running   0               8m19s
kube-ovn-cni-67qkz                    1/1     Running   0               8m19s
kube-ovn-cni-96p6z                    1/1     Running   3 (3m24s ago)   8m19s
kube-ovn-cni-qhzfc                    1/1     Running   5 (4m3s ago)    8m19s
kube-ovn-controller-57d797696-6gb9p   1/1     Running   2 (3m12s ago)   8m18s
kube-ovn-controller-57d797696-spq9c   1/1     Running   0               8m19s
kube-ovn-monitor-6f5694b869-lw58g     1/1     Running   0               8m19s
kube-ovn-pinger-4twsn                 1/1     Running   0               8m19s
kube-ovn-pinger-8lfrn                 1/1     Running   3 (4m24s ago)   8m19s
kube-ovn-pinger-gt6r6                 1/1     Running   5 (4m32s ago)   8m19s
kube-ovn-pinger-tbg27                 1/1     Running   0               8m19s
ovn-central-97d8494d7-vtl8g           1/1     Running   0               8m19s
ovn-central-97d8494d7-zzvp2           1/1     Running   0               8m18s
ovs-ovn-2fsbp                         1/1     Running   0               8m18s
ovs-ovn-7k7tc                         1/1     Running   0               8m18s
ovs-ovn-t5bj9                         1/1     Running   0               8m18s
ovs-ovn-wbh98                         1/1     Running   0               8m18s
```


# 也可以通过克隆仓库进行手动安装
