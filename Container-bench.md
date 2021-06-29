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

## 案例

### 批量部署

```shell
# 普通容器批量部署
make deploy.perf-density.test-density.noop.300.10 -f Makefile_network

# kata容器批量部署
make deploykata.perf-density.test-density.noop.10.10.512Mi.250m -f Makefile_network
make deploykata.perf-density.test-density.noop.10.10.8Gi.2 -f Makefile_network

# 挂载静态evs卷，需要配置az、region、创建evs卷，卷id写入vol文件，执行如下步骤
# config.env中的配置可以通过环境变量修改，如下volumes替换成vol
# 挂卷场景注意pv,pvc,deploy配置同名，如下：test-vol
make volumes=vol pv.static115.test-vol.100.10Gi -f Makefile_network
make volumes=vol pvc.static115.test-vol.100.10Gi -f Makefile_network
make deploy.perf-density-evs.test-vol.noop.100.1 -f Makefile_network

# 清理资源：逐个清理带标签created_by:perf-test的资源
make clean -f Makefile_network
# 清理资源：并发清理带标签created_by_perf-test并且资源名称以vol开头的资源
make pclean.vol -f Makefile_network
```

### 启动监控

```shell
# 监控节点和以test-density开头的应用
make watch.test-density -f Makefile_network
# 监控pni
make watchpni -f Makefile_network
# 监控pod
make watchpod.test-density -f Makefile_network
```

### 网络测试

#### L4 测试

##### 准备容器

```shell
# L4测试
kubectl create ns example
make namespace=example server
#普通容器
make namespace=example deploy.perf-l4.l4-server.l4-server:true.1.1 -f Makefile_network
make namespace=example deploy.perf-l4.l4-client.l4-client:true.1.2 -f Makefile_network
make namespace=example svc.svc.l4-server.l4-svc.1.1 -f Makefile_network
#主机网络
make namespace=example deployhost.perf-l4.l4-server-host.l4-server:true.1.1 -f Makefile_network
make namespace=example deployhost.perf-l4.l4-client-host.l4-client:true.1.2 -f Makefile_network
#kata
make namespace=example deploykata.perf-l4.l4-server-kata.l4-server:true.1.1.512Mi.250m -f Makefile_network
make namespace=example deploykata.perf-l4.l4-client-kata.l4-client:true.1.2.512Mi.250m -f Makefile_network
```

##### 基础4项

```shell
# 操作系统内核参数修改
make ds.connect.prepare.l4-client:true -f Makefile_network
make clean.ds -f Makefile_network
make ds.connect.prepare.l4-server:true -f Makefile_network
make clean.ds -f Makefile_network
# 不限资源: pod -> 时延/吞吐/PPS/CPS -> pod
servers=l4-server-1 l4-server-host-1 l4-server-kata-1 
clients=l4-client-1 l4-client-host-1 l4-client-kata-1
# 参见：examples/l4/l4_check.sh
function start_servers(
function lat(){
function bw(){
function pps(){
function cps(){
# 
function check(){
   from_app=$1
   server_app=$2
   lat $from_app $server_app
   bw $from_app $server_app
   pps $from_app $server_app
   cps $from_app $server_app
   sleep 10
   echo "end   $from $to:        `date +%Y-%m-%d' '%H:%M:%S.%N`"
}
# test
for client in $clients; do
    for server in $servers; do
        check $client $server
    done
done
```

##### 资源消耗（待补充）

```shell
# 单流
#TCP带宽、UDP带宽
#TCPQPS、UDPQPS
#TCP新建

# 多流
# ...
```

#### L7测试

##### 外部调用

```shell
# client(集群内（容器）、集群外) -> svc,nodeport,lb,http,https -> server
# 通过kubectl get ingress; kubectl get svc ; kubectl get pods可以查询服务发布情况和实例部署情况

# 测试容器直通：在标签为perf-server=true节点上启动应用，后端实例数可通过PODS设置，从nodec_ip发送请求
make nodec_ip="1.1.1.1 1.1.1.2" servers=perf QPS=0 CONNECT=256 PODS=1 l7_pod.pod.container.perf -f Makefile_network

# 测试lbv3 LoadBalancer：
make nodec_ip="1.1.1.1 1.1.1.2" servers=perf QPS=0 CONNECT=256 PODS=1 l7_lb.lbv3.container.perf -f Makefile_network

# 测试lbv3 HTTP：
make nodec_ip="1.1.1.1 1.1.1.2" servers=perf QPS=0 CONNECT=256 PODS=1 l7_lb.lbv3http.container.perf -f Makefile_network

# 测试lbv3 HTTPs：需要提前准备证书：config.env对应配置秘钥：ingress_secret=test
make nodec_ip="1.1.1.1 1.1.1.2" servers=perf QPS=0 CONNECT=256 PODS=1 l7_lb.lbv3https.container.perf -f Makefile_network

# 客户端地址常见有：本AZ内其他flavor。
# 服务端可但单独创建。
make deploy.perf-nginx.l7server.perf-server:true.1.1 -f Makefile_network
make svc.lbv3.perf-server.svc-lbv3.1.1 -f Makefile_network
make svc.lbv3http.perf-server.svc-lbv3http.1.1 -f Makefile_network
make svc.lbv3https.perf-server.svc-lbv3https.1.1 -f Makefile_network
make ingress.lbv3http.svc-lbv3http.ingress-lbv3http.1.1 -f Makefile_network
make ingress.lbv3https.svc-lbv3https.ingress-lbv3https.1.1 -f Makefile_network
make nodec_ip="1.1.1.1 1.1.1.2" QPS=0 CONNECT=256 svc_ip=http://192.168.32.110 server=perf-server-1 out_invoke -f Makefile_network > logs/xxxx.log

# 测试项：
1. 资源不限情况下，不限QPS，看最大QPS
2. 资源限制情况下，不限QPS，看最大QPS
3. 限制QPS，满足server端资源合理范围（CPU50%-80%）内，看时延
```

内部调用

```shell
# 容器->svc->容器
make clients=perf servers=perf HALF=<half> QPS=<qps> CONNECT=<connect> shortpod.container.perf.perf.<server_nums>.<client_nums> -f Makefile_network
make clients=perf servers=perf HALF=<half> QPS=<qps> CONNECT=<connect> shortsvc.container.perf.perf.<server_nums>.<client_nums> -f Makefile_network
make clients=perf servers=perf HALF=<half> QPS=<qps> CONNECT=<connect> longpod.container.perf.perf.<server_nums>.<client_nums> -f Makefile_network
make clients=perf servers=perf HALF=<half> QPS=<qps> CONNECT=<connect> longsvc.container.perf.perf.<server_nums>.<client_nums> -f Makefile_network
```

### 弹性伸缩长稳

```shell
crontab -e
10 * * * * bash /root/container-bench/examples/autoscaler/up.sh
30 * * * * bash /root/container-bench/examples/autoscaler/down.sh
bash /root/container-bench/examples/autoscaler/look.sh
```
