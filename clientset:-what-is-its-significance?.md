clientset, in a nutshell, is the client to access various resources on API server.

# type definitions
## kubernetes.clientset

This is the built-in for resources defined in the in-tree kubernetes code base.

* Interface

kubernetes.Interface, appearing clientset.Interface in many places,  aggregates __ALL__ built-in resources in the fashion factory-method, in slots of GV(Group + Version), e.g.
```
CoreV1() corev1.CoreV1Interface
```
gets back the methods (GCRUDLWP) of the core v1 resources, and update with the status sub resource, plus the method that returns the generic rest.Interface, see REST types section.

* Struct clientSet

## REST types
package: client-go/rest/

* rest.Interface
interface to access API in REST fashion, including Get/Post/Put/Delete/Patch methods, plus getters of ratelimiter and the GV to serve.

* RESTClient
Using http protocol to implement CRUD + List/Watch ops.

## clientset of CRD
//todo

# How to get hold of it?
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