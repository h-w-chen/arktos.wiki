clientset, in a nutshell, is the client to access various resources on API server. Without full understanding of them, lister/watcher(informer) is impossible to comprehend.

# Type Definitions
## kubernetes.clientset

This is the built-in for resources defined in the in-tree kubernetes code base.

* Interface

kubernetes.Interface, appearing clientset.Interface in many places,  aggregates __ALL__ built-in resources in the fashion factory-method, in slots of GV(Group + Version), e.g.
```
CoreV1() corev1.CoreV1Interface
```
gets back the methods (GCRUDLWP) of the core v1 resources, and update with the status sub resource, plus the method that returns the generic rest.Interface, see REST types section.

* Struct Clientset

concrete type of kubernetes.Interface.

## GV-scoped types
There are interface and concrete struct accessing GV-scope resources for each GV. If you only work within a specific GV, GV-scope types suffice, instead of the broader kubernetes.Interface or kubernetes.Clientset.

* GV-Interface

* GV-Client

typical definition is like
```go
// CoreV1Client is used to interact with features provided by the  group.
type CoreV1Client struct {
	restClients []rest.Interface
	configs     *rest.Config
	mux         sync.RWMutex
}
```

Every GV-Client has a similar run() method, which watches for the rest.Config update (e.g. adding or removing KubeConfig entries), and change its configs member to reflect this update.

## REST generic types
package: client-go/rest/

* rest.Interface

Interface to access API in REST fashion, including Get/Post/Put/Delete/Patch methods, plus getters of ratelimiter and the GV to serve. Any GV-scoped client is based on this generic REST interface. 

* rest.RESTClient

Using http protocol (content type could be json or protobuf/grpc) to implement CRUD + List/Watch ops, with a http.Client object.

## clientset of CRD
CRD also has GV, hence

* GV-Interface

For each resource, has R-Getter() returning R-Interface

* GV-Client

very similar to built-in GV-Client, but working with CRD-typed Resource.

# How to get hold of these clients?
the critical part is restclient.Config
```go
type Config struct {
	config                []*KubeConfig
	downstreamNotifyChGrp *bcast.Group
	mux                   sync.RWMutex
}

type KubeConfig struct {
	Host string
	APIPath string
	ContentConfig

	Username string
	BearerToken string
        ...

	TLSClientConfig

	UserAgent string
	QPS float32
	Burst int

	RateLimiter flowcontrol.RateLimiter

	Timeout time.Duration
}
```

If we have resttclient.Config, it is easy to create (kubernetes or CRD's) Interface using that.
```go
	client, err := clientset.NewForConfig(config)
        // or, it slternative form
	// client := clientset.NewForConfigOrDie(config)

```

* from kubeconfig file
```go
    import ("k8s.io/client-go/tools/clientcmd")
    ...
    config, err := clientcmd.LoadFromFile(kubeconfigPath)
```

* from in-cluster (service account)
If client is inside of a running pod, it can uses credential (token file, and root CA cert file) of service account of that pod to generate a valid config. API server is identified by env vars KUBERNETES_SERVICE_HOST, KUBERNETES_SERVICE_PORT.

```go
    import ("k8s.io/client-go/rest")
    ...
    kubeconfig, err = rest.InClusterConfig()
```

## How are these client packages generated?
* built-in clients & clientset
```bash
./hack/update-codegen.sh
```
which eventually call below comand to have kubernetes.clientset generated
```
_output/bin/client-gen --output-base vendor \
       --output-package=k8s.io/client-go \
       --clientset-name=kubernetes \
       --input-base=k8s.io/kubernetes/vendor/k8s.io/api \
       --input=core/v1,admissionregistration/v1,admissionregistration/v1beta1,apps/v1,apps/v1beta1,apps/v1beta2,auditregistration/v1alpha1, \
authentication/v1,authentication/v1beta1,authorization/v1,authorization/v1beta1,autoscaling/v1,autoscaling/v2beta1, \
autoscaling/v2beta2,batch/v1,batch/v1beta1,batch/v2alpha1,certificates/v1beta1,coordination/v1beta1,coordination/v1,  \
extensions/v1beta1,events/v1beta1,networking/v1,networking/v1beta1,node/v1alpha1,node/v1beta1,policy/v1beta1,rbac/v1,  \
rbac/v1beta1,rbac/v1alpha1,scheduling/v1alpha1,scheduling/v1beta1,scheduling/v1,settings/v1alpha1,storage/v1beta1,storage/v1,storage/v1alpha1 \
       --go-header-file /home/howell/work/arktos/hack/boilerplate/boilerplate.generatego.txt
```


* CRD go client & clientset

as a general practice, ```CODEGEN_PKG=./vendor/k8s.io/code-generator vendor/k8s.io/code-generator/hack/update-codegen.sh```