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
// TODO