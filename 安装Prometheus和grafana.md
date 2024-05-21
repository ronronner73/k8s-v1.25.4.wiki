#下载
wget https://get.helm.sh/helm-v3.13.3-linux-amd64.tar.gz

# 解压压缩包

tar -zxvf helm-v3.13.3-linux-amd64.tar.gz

# 在解压目中找到helm程序，移动到需要的目录中
sudo mv linux-amd64/helm /usr/local/bin/helm
#验证 
helm version

添加 chart 仓库了

# 添加公用的仓库

[bigdata@k8s-master module]$ helm repo add bitnami https://charts.bitnami.com/bitnami

# 配置helm阿里源地址

[bigdata@k8s-master module]$ helm repo add aliyun https://kubernetes.oss-cn-hangzhou.aliyuncs.com/charts

# 查看仓库

[bigdata@k8s-master module]$ helm repo list

当添加完成，就可以看到可以被安装的 chart 列表了：

helm search repo bitnami 
helm search repo aliyun 

# 下载Prometheus0.13


二进制安装
[bigdata@k8s-master module]$ git clone https://github.com/prometheus-operator/kube-prometheus.git -b release-0.13

3.2 安装kube-prometheus
安装manifest/setup目录下的所有yaml文件。

[bigdata@k8s-master kube-prometheus]$ kubectl apply --server-side -f manifests/setup

[bigdata@k8s-master kube-prometheus]$ cd manifests/setup/ 

[bigdata@k8s-master setup]$ until kubectl get servicemonitors --all-namespaces ; do date; sleep 1; echo ""; done

[bigdata@k8s-master setup]$ cd ../.. 

[bigdata@k8s-master kube-prometheus]$ kubectl apply -f manifests/

我们通过下面的命令查看安装进度。

[bigdata@k8s-master kube-prometheus]$ kubectl get all -n monitoring 

解决镜像拉取失败的问题 

<img width="461" alt="image" src="https://github.com/ronronner73/k8s-v1.25.4/assets/115949632/3a75a37d-64af-4ca9-bd09-350f6dc3960b">

通过web访问Prometheus和Grafana 

cd kube-prometheus/manifests/

vi alertmanager-service.yaml

修改
`spec:
  type: NodePort
  ports:
  - name: web
    port: 9093
    targetPort: web`

kubectl apply -f alertmanager-service.yaml


vi grafana-service.yaml

`spec:
  type: NodePort
  ports:
  - name: http
    port: 3000
    targetPort: http`

kubectl apply -f grafana-service.yaml

vi prometheus-service.yaml

`spec:
  type: NodePort
  ports:
  - name: web
    port: 9090
    targetPort: web`

kubectl apply -f prometheus-service.yaml

kubectl get svc -n monitoring

<img width="625" alt="image" src="https://github.com/ronronner73/k8s-v1.25.4/assets/115949632/a718dda7-6c92-444d-8fa6-5ad46712104b">
