# Container-bench

## 准备

获取地址：https://github.com/HWContainer/container-bench

```shell
# 1. 安装kubectl,配置kubeconfig：参考集群->命令行工具->kubectl
# 2. 命令行登录swr：搜素服务swr->登录指令
# 3. 配置container-bench的配置：swr仓库[，ingress证书][，客户端服务端标签][,外部节点地址][,az]
cp config.env.tpl config.env
## 主要配置清单：见config.env配置说明
# 4.（可选）导入镜像
make base_image
# 5. (可选)给节点/节点池打标签
# 6. 启动灯台POD
make server
# 7.（可选：测试外部网络时执行）预置外部节点,后面可以考虑用ansible
make prepare_client -f Makefile_network
# 8. 启动监控
make metrics
make regist -f Makefile_network
```

### config.env配置说明

```shell
#config.env配置说明
#重点：swr地址，make base_image将公网路径镜像（在dockerfile目录描述）推送到该地址
swr=swr.cn-north-7.myhuaweicloud.com/paas_perf
#镜像名称和版本，对应deploy-template有同名模板，根据功能需求，可以新增模板和镜像配置
#创建命令：make deploy(kata/host).<deploy-template>.<basename>.<labels>.<counts>.<replicas>[.<mem>[.<cpu>]] -f Makefile_network
baseimage=perf-nginx:v10.1
image=perf-nginx:v10-test
perf-nginx=perf-nginx:v10.1
perf-l4=perf-nginx:v10.1
perf-density=perf-nginx:v10.1
perf-density-evs=perf-nginx:v10.1
perf-affinity=perf-nginx:v10.1
perf-fortio=fortio
serverimage=perf-nginx:v10.1
fortioimage=fortio
processimage=process-exporter-0602-1
nodeimage=node-exporter:v1.0.1
grafanaimage=grafana:7.1.4
prometheusimage=prometheus
sysbench=sysbench:1.0.17-centos7
memtier=memtier:1.3.0-centos7
dnsperf=dnsperf:2.4.2-centos7
resource=resource-consumer:1.5
#--------未使用
namespace=default
endpoint=https://cci.cn-north-4.myhuaweicloud.com
cce=https://cce.cn-north-4.myhuaweicloud.com
iam=https://iam.cn-north-4.myhuaweicloud.com
domain=
user=
password=
project=cn-north-4

control_plane=/root/.kube/config
default_cluster=/root/.kube/config
cluster_list=

prometheus_url=
evs=evs-cce
nfs=nfs-cce
node=172.17.62.223
nodec=47.110.70.89
nodem=172.18.7.170
#--------未使用

# 应用间访问的节点标签
servers=root
clients=root
# 发布ingress时使用，需要在namespace下创建一个名为test的IngressTLS类型的secret
ingress_secret=test
# 测试存储，ELBv3情况下需要配置az和region
az=cn-north-7c
region=cn-north-7
# 外部请求时，客户端的地址
nodec_ip=172.16.5.158

# vpc安全组id列表文件，创建yangtse_sg时使用sgs_ids文件中的安全组id
sgs_ids=sgs_ids
# volume id列表文件，创建pv时使用volumes文件中的volume id
volumes=volumes
# perf-density等应用，启动命令中ping的地址，不指定情况下从同namespace下的perf-server-1获取
PINGSERVER=
```