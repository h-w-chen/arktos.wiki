# Shared Informer
package; k8s.io/cliient-go/tools/cache

SharedInformer provides eventually consistent linkage fo its client to the authoritive state of a given collection of objects.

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

