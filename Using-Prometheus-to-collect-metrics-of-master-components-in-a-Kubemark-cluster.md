Relevant metrics are critical for a production system; Kubernetes in kubemark cluster is no exception. 

Recently we are investigating K8S performance, which heavily relies on careful checking some KPI metrics of kubemark core components - in other words, we need to ability to collect and query K8S master's metrics data.

Kubernetes master components, namely etcd, API server, controller manager, and scheduler, have built-i ability to able to expose metrics endpoints; however, it still needs a upper-level system to collect and manage these exposed metrics. Prometheus is the de facto package to fulfill such upper-level functionalities. This blog explains what should be added to the kubemark script set that enables the minimum prometheus service.

* Enabling API server insecure port (not applicable to k8s 1.20+)
This is convenience - prometheus is able to scrap via https, but it is much easier to collect via http. ENABLE_APISERVER_INSECURE_PORT is the env var in kubemark script, setting true would make it listening on 8080 port in http mode, besides the https mode. We need to ensure it an effective env var at kubemark master in cluster/gce/util.sh:
```
function build-linux-kube-env {
   rm -f ${file}
   cat >$file <<EOF
 CLUSTER_NAME: $(yaml-quote ${CLUSTER_NAME})
+ENABLE_APISERVER_INSECURE_PORT: $(yaml-quote ${ENABLE_APISERVER_INSECURE_PORT:-true})
 ENV_TIMESTAMP: $(yaml-quote $(date -u +%Y-%m-%dT%T%z))
 ...
```
* Creating firewall rule to allow ingresss access to prometheus port 9090
```bash
gcloud compute firewall-rules create "${MASTER_NAME}-prometheus" \
    --project "${NETWORK_PROJECT}" \
    --network "${NETWORK}" \
    --source-ranges "0.0.0.0/0" \
    --allow tcp:9090
```
* Configuring prometheus' collecting sources
```yaml
global:
  scrape_interval: 10s
scrape_configs:
- job_name: collect-etcd
  static_configs:
  - targets: ['127.0.0.1:2382']
- job_name: collect-k8s-api
  static_configs:
  - targets: ['127.0.0.1:8080']
- job_name: collect-k8s-controllers
  static_configs:
  - targets: ['127.0.0.1:10252']
- job_name: collect-k8s-sched
  static_configs:
  - targets: ['127.0.0.1:10251']
```
* Installing and running prometheus on master server
```bash
nohup ./prometheus --config.file="path/to/prometheus-config.yaml" --web.listen-address=":9090" --web.enable-admin-api > prometheus.log 2>&1 &
```


For K8S 1.20+, insecure-port parameter has been removed. We need to figure out other ways to access API server metrics. Also, the controller manager expose metrics via https mode at 10257 port by default, which would break the previous prometheus setting. see
https://octetz.com/docs/2018/2018-12-05-securing-controller-and-scheduler/ to understand the problem in more detail.
* scraping using https mode by Authrization header (given the bearer token of local-admin cluster role)
```yaml
global:
  scrape_interval: 10s
scrape_configs:
- job_name: collect-etcd
  static_configs:
  - targets: ['127.0.0.1:2382']
- job_name: collect-k8s-api
  scheme: https
  bearer_token: 'RhHk7SXvDgfcnNFt1liR1BBd5RnGsGD9'
  tls_config:
    insecure_skip_verify: true
  static_configs:
  - targets: ['127.0.0.1:443']
- job_name: collect-k8s-controllers
  scheme: https
  bearer_token: 'RhHk7SXvDgfcnNFt1liR1BBd5RnGsGD9'
  tls_config:
    insecure_skip_verify: true
  static_configs:
    - targets: ['127.0.0.1:10257']
```


