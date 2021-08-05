When kubelet attempts to start a pod, it has to have configmap/secret resources as defined in the pod spec. This blog describes how kubelet manages these pod-dependent resources.

This post is based on Arktos 0.7 code (roughly K8S 1.15-1.18).

## What are the resources a pod depends on?

kubelet iterates pod spec to get out all configmap/secret names. their namespace and tenant share the same as the pod.

## How are the resources be managed?

Ultimately, these resources are provided from API server, of course. There are 3 approaches for kubelet to get them: simple Get, via TTL-based cache, via watch-based store. It is not for sure which one is the best; the default approach is watch-based store, indicating in regular cases watch-based store is probably the one you should choose.

### Simple Get approach

trivial - whenever kubelet needs a resource for the pod being started, it issue GET command to retrieve the resource from API server. Simple, but inefficient when the same resources are frequently fetched.

### Watch-based store

Its core lies in the list/watch-based object store.

Whenever a pod is created (or updated), it will check if the resources having existing pods depend on; if not yet, i.e. the resources are not in the store, it will start individual watches for them - each resource has its own cache.store, with replenishing functionality (using Reflector watching a specific resource and ensuring any changes to be reflected in the given store; its Run method will start list/watch operation for the specific resource).

The store of each resource, is actually a map object, containing only one resource. All these single-resource stores are aggregated in the (upper) watch-based store.

As the list/watch op only happens when a new resource is needed, kubelet may have a bit latency to get the resource for the first time.

### TTL+get-based cache store

Its core lies in the TTL-based store, with get op to refresh. The default TTL is 1 minute; each node can customize TTL value repected by the kubelet cache store. 

On getting the resource from the store, if the cached resource has expired out of TTL, it will attempt to fetch from the source API server. 

## A bit insight: Object Store Manager

The resources are managed in object store - be it the watch-based, or TTL+get-based. Regardless of the store type, there is a manager object to unify serving pod for the resource requests. In code, its struct is named cacheBasedManager, in a sense that store is sort of cache.

On RegisterPod call, it delegates to the underlying store about all its depending resources, by calling store's AddReference method. For the first time a resource is delegated, object store will take whatever proper to start to fetch the resource - this is internal of specific store.

On UnregisterPod call, it calls store's DeleteReference method against all its depending resource, to let the store to handle those resources properly, e.g. stop the watch go-routine for the individual resource in watch-based store.
