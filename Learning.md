知识学习文档
# k8s
## 1 k8s架构和基本组件
![image](https://github.com/ronronner73/k8s-v1.25.4/assets/115949632/585174a7-f466-4727-9aff-da377dd3caf6)
## 1.1 主节点服务 - Master 架构
作为管理集群状态的 Master 节点，它主要负责接收客户端的请求，安排容器的执行并且运行控制循环，将集群的状态向目标状态进行迁移。一个集群中至少有一个 master 节点，在没有 worker 节点的情况下， Pod 也可以部署到 master 节点上。如果集群中的节点数量非常多，则可考虑扩展 master 节点，使用多个 master 节点控制集群。一个主节点中包含以下访问：

* 一个 API 服务(kube-apiserver)
* 一个调度器(kube-scheduler)
* 各种各样的控制器
* 一个存储系统(etcd)，存储集群的状态、容器的设置、网络配置等数据

### 1.1.1 kube-apiserver
apiserver提供了资源操作（与 etcd 集群通信）的唯一入口，并提供认证、授权、访问控制、API注册和发现等机制。
* 整个集群管理的 API 接口：所有对集群进行的查询和管理都要通过 API 来进行
* 集群内部各个模块之间通信的枢纽：所有模块之间并不会互相调用，而是通过和 API Server 打交道来完成各自的工作
* 集群安全控制：API Server 提供的验证和授权保证了整个集群的安全


## 工作节点 - Node 架构
Node 组件运行在每一个节点上（包括 master 节点和 worker 节点），负责维护运行中的 Pod 并提供 Kubernetes 运行时环境。主要由 kubelet 和 kube-proxy 两部分组成。

reference
https://www.cnblogs.com/whuanle/p/15586845.html

