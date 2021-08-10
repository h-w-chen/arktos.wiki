package: k8s.io/cliient-go/tools/cache

Informer, is the key to understand K8S controller framework. The purpose of informer, is to have a notification hookup mechanism for resources on API server, with the help of local cache store.

Each informer, no matter what its type is, has a companion ResourceEventHandler, which is triggered to handle CUD events of the resources.

```
type ResourceEventHandler interface {
	OnAdd(obj interface{})
	OnUpdate(oldObj, newObj interface{})
	OnDelete(obj interface{})
}
```

# (Vanilla) Informer
It works for one controller to handle one kind of resources. Actually, there is no such informer object, but a local store plus a controller, combined as concept of informer.

* Interface 

The controller continues populating/updating the store using lw, while also provides event notifications.
```
type Controller interface {
	Run(stopCh <-chan struct{})
	RunWithReset(stopCh <-chan struct{}, filterBounds []filterBound)
	HasSynced() bool
	LastSyncResourceVersion() string
}
```
* struct
controller struct has Config field, which is the core component, containing settings for a controller:
```
type Config struct {
    Queue
    ListWatcher                  // lw object list/watch objects
    Process ProcessFunc          // hookup point of the Event Handler
    ObjectType runtime.Object    // the type of your objects
    FullResyncPeriod
    ShouldResync
    RetryOnError
}
```

controller.Run(...) shall be run in go-routine, continues until being signaled to stop (via stopCh).

# Shared Informer
It works more efficient when a type of resource are handled by more than one controllers. However, as there probably are multiple controllers being interested in the notification, each controller is better to use a dedicated work queue to track them (the real processing is typically happening in background go-routine). 

In order to ensure informer can be shared, you need to use informer factory to get an informer. The sharedInformerFactory looks the existing ones for the resource type; if found, use the existing one; otherwise, create a new informer (see InformerFor method body). 

SharedInformer provides eventually consistent linkage for its client to the authoritative state of a given collection of objects.

An object is identified by {GV, kind, ns, name}. The objects can be filtered by ns/label/field selector. These objects is kept in local cache, exposed by Store(). The cached store has a key for each object, in ns/name or name form.

The companion component is ResourceEventHandler, or informer's client.

package: k8s.io/client-go/informers

## Factory types
### interface
SharedInformerFactory interface defines various factory methods for all known GV, plus a cache sync wait method:
```
    Core() core.Interface  // to create informers of various R of core/v1
    Node() node.Interface  // to create informers of R (runtime class) of core/(v1alpha + v1beta)
    ...
    WaitForCacheSync(stopCh <-chan struct{}) map[reflect.Type]bool  // waits for all started informers' cache were synced
```
### struct
sharedInformerFactory, with its WaitForCacheSync(...) iterates all the informers this factory contains, and call cache.WaitForCacheSync(., informer.HasSynced)

## KCM shared informer

KCM keeps a ControllerContext struct, which is used - as the context - to create all controllers (e.g. service controller, node life cycle controller),
```
type ControllerContext struct {
    ...
    ClientBuilder controller.ControllerClientBuilder  // factory to create a client
    InformerFactory informers.SharedInformerFactory   // factory object to create informers
    ...
    AvailableResources map[schema.GroupVersionResource]bool  // GVR set

    InformersStarted chan struct{}                    // signal when all the controllers have been running; 
                                                      // after that, okay to start individual controller's shared informers
}
```

This context object is created by function, as its name indicates, CreateControllerContext(...), by taking the (adjusted) CLI arg, clientset factory. informers factory, along with other fields of context, is created in this function body.
```
    versionedClient := rootClientBuilder.ClientOrDie("shared-informers")
    sharedInformers := informers.NewSharedInformerFactory(versionedClient, ResyncPeriod(s)())
    ...
```

