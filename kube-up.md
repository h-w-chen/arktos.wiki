### to start kube-up
```
make clean
make quick-release

export RUN_PREFIX=flannel-010422

# 1x1x1 scale-out
export SCALEOUT_CLUSTER=true SCALEOUT_TP_COUNT=1 SCALEOUT_RP_COUNT=1

export KUBE_GCE_MASTER_PROJECT="ubuntu-os-cloud" KUBE_GCE_NODE_PROJECT="ubuntu-os-cloud" KUBE_GCI_VERSION="ubuntu-2004-focal-v20211202" KUBE_GCE_MASTER_IMAGE="ubuntu-2004-focal-v20211202" KUBE_GCE_NODE_IMAGE="ubuntu-2004-focal-v20211202" PROXY_IMAGE="ubuntu-2004-focal-v20211202"

export KUBEMARK_NUM_NODES=100 NUM_NODES=1 SCALEOUT_CLUSTER=false SCALEOUT_TP_COUNT=2 SCALEOUT_RP_COUNT=2 

export MASTER_DISK_SIZE=500GB MASTER_ROOT_DISK_SIZE=500GB KUBE_GCE_ZONE=us-west2-b MASTER_SIZE=n1-highmem-32 NODE_SIZE=n1-highmem-16 NODE_DISK_SIZE=500GB GOPATH=$HOME/go KUBE_GCE_ENABLE_IP_ALIASES=true KUBE_GCE_PRIVATE_CLUSTER=true CREATE_CUSTOM_NETWORK=true KUBE_GCE_INSTANCE_PREFIX=${RUN_PREFIX} KUBE_GCE_NETWORK=${RUN_PREFIX} ENABLE_KCM_LEADER_ELECT=false ENABLE_SCHEDULER_LEADER_ELECT=false ETCD_QUOTA_BACKEND_BYTES=8589934592 SHARE_PARTITIONSERVER=false LOGROTATE_FILES_MAX_COUNT=200 LOGROTATE_MAX_SIZE=200M KUBE_ENABLE_APISERVER_INSECURE_PORT=true KUBE_ENABLE_PROMETHEUS_DEBUG=true KUBE_ENABLE_PPROF_DEBUG=true TEST_CLUSTER_LOG_LEVEL=--v=2 HOLLOW_KUBELET_TEST_LOG_LEVEL=--v=2 GCE_REGION=us-west2-b

// may need to change?
KUBE_GCE_MASTER_PROJECT=workload-controller-manager
KUBE_GCE_MASTER_IMAGE=arktos-ubuntu-20
KUBE_GCE_NODE_PROJECT=workload-controller-manager
KUBE_GCE_NODE_IMAGE=arktos-ubuntu-20
PROXY_IMAGE=arktos-ubuntu-20

// the smaller scaled one
export KUBEMARK_NUM_NODES=0 NUM_NODES=0 
export MASTER_DISK_SIZE=50GB MASTER_ROOT_DISK_SIZE=50GB MASTER_SIZE=n1-highmem-4
export NODE_DISK_SIZE=50GB NODE_SIZE=n1-highmem-4

## more verbose
export KUBELET_TEST_LOG_LEVEL=--v=4

## cni ??
export NETWORK_PROVIDER=cni NETWORK_POLICY_PROVIDER=bridge

./cluster/kube-up.sh

# or, in one go
NETWORK_POLICY_PROVIDER=bridge NETWORK_PROVIDER=cni ./cluster/kube-up.sh 2>&1 | tee /tmp/kkk1+1.log
NETWORK_PROVIDER=mizar ./cluster/kube-up.sh 2>&1 | tee /tmp/mmm2+2x2.log 
```

after the cluster is up,
```
./cluster/kubectl.sh taint nodes --all node-role.kubernetes.io/master-
./cluster/kubectl.sh uncordon <master-node>
kubectl taint nodes --all node.kubernetes.io/network-unavailable-
```

may need to
```
GOLANG_VERSION=${GOLANG_VERSION:-"1.13.9"}
wget https://dl.google.com/go/go${GOLANG_VERSION}.linux-amd64.tar.gz -P /tmp
sudo tar -C /usr/local -xzf /tmp/go${GOLANG_VERSION}.linux-amd64.tar.gz
export PATH=$PATH:/usr/local/go/bin

sudo iptables -t nat -A OUTPUT -p tcp -d 10.0.0.1 --dport 443 -j DNAT --to-destination <api-server-ip>:443
```