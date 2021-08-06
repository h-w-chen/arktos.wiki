# Shared Informer

## Factory types
### interface
SharedInformerFactory interface defines various factory methods for all known GV, e.g.
```
    Core() core.Interface
```
### struct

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

