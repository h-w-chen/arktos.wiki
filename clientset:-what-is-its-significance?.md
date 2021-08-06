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

```

If we have resttclient.Config, it is easy to create (kubernetes or CRD's) Interface using that.
```go
```

* from kubeconfig file
```
import ("k8s.io/client-go/tools/clientcmd")
...
config, err := clientcmd.LoadFromFile(kubeconfigPath)

```
* from in-cluster (service account)
// todo