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
