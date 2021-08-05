When kubelet attempts to start a pod, it has to have configmap/secret resources as defined in the pod spec. This blog describes how kubelet manages these pod-dependent resources.

This post is based on Arktos 0.7 code (roughly K8S 1.15-1.18).

## To identify resources a pod depends on

kubelet iterates pod spec to get out all configmap/secret names. their namespace and tenant share the same as the pod.

## To get these resources

Ultimately, these resources are provided from API server, of course. There are 3 approaches for kubelet to get them: simple Get, via TTL-based cache, via watch-based store. It is not for sure which one is the best; the default approach is watch-based store, indicating in regular cases watch-based store is probably the one you should choose.

* Simple Get approach

trivial - whenever kubelet needs a resource for the pod being started, it issue GET command to retrieve the resource from API server. Simple, but inefficient when the same resources are frequently fetched.

* Watch-based store

// todo

* TTL-based cache store

// todo

