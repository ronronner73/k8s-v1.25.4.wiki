知识学习文档
# k8s
## 1 k8s架构和基本组件
![image](https://github.com/ronronner73/k8s-v1.25.4/assets/115949632/585174a7-f466-4727-9aff-da377dd3caf6)
## 1.1 主节点服务 - Master 架构
作为管理集群状态的 Master 节点，它主要负责接收客户端的请求，安排容器的执行并且运行控制循环，将集群的状态向目标状态进行迁移。一个集群中至少有一个 master 节点，在没有 worker 节点的情况下， Pod 也可以部署到 master 节点上。如果集群中的节点数量非常多，则可考虑扩展 master 节点，使用多个 master 节点控制集群。一个主节点中包含以下访问：

* 一个 API 服务(kube-apiserver)
* 一个调度器(kube-scheduler)
* 各种各样的控制器
* 一个存储系统(etcd)

### 1.1.1 kube-apiserver
apiserver提供了资源操作（与 etcd 集群通信）的唯一入口，并提供认证、授权、访问控制、API注册和发现等机制。API Server提供了一些命令行工具和Web界面，以便用户可以便用户方便地管理和监控集群。

* 整个集群管理的 API 接口：所有对集群进行的查询和管理都要通过 API 来进行
* 集群内部各个模块之间通信的枢纽：所有模块之间并不会互相调用，而是通过和 API Server 打交道来完成各自的工作
* 集群安全控制：API Server 提供的验证和授权保证了整个集群的安全

### 1.1.2
### 1.1.3
### 1.1.4 Etcd
etcd是一个开源的**分布式键值存储系统**，它被用作Kubernetes的数据存储后端。Etcd存储了整个集群的状态信息，包括容器的运行状态、配置信息、监控信息等。etcd使用**Raft一致性算法**来确保在集群中的各个节点之间的数据一致性，并提供了简单的HTTP+JSON API，方便与其他系统进行集成。

在 etcd 整个架构中，有一个非常关键的概念叫做 quorum，quorum 的定义是(n+1)/2，也就是说超过集群中半数节点组成的一个团体，在 3 个节点的集群中，etcd 可以容许 1 个节点故障，也就是只要有任何 2 个节点可用，etcd 就可以继续提供服务。同理，在 5 个节点的集群中，只要有任何 3 个节点可用，etcd 就可以继续提供服务，这也是 etcd 集群高可用的关键。

etcd中的键可以与租约（Lease）关联，每个租约都有一个过期时间（TTL）。键值对的租约机制可以用于监控和服务发现。


## 工作节点 - Node 架构
Node 组件运行在每一个节点上（包括 master 节点和 worker 节点），负责维护运行中的 Pod 并提供 Kubernetes 运行时环境。主要由 kubelet 和 kube-proxy 两部分组成。

reference
https://www.cnblogs.com/whuanle/p/15586845.html
https://www.infoq.cn/article/zqzelyy57xgvb6ecxcfb

