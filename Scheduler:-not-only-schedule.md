We all know the scheduler of a Kubernetes cluster assigns pods to nodes on which kubelet will run them. Actually, scheduler also does the opposite thing - un-schedules, a.k.a. preempts, some running pods from a node, in order to make room of resources on nodes. Scheduling, and un-scheduling, like two sides of a coin, make a full story of scheduler.

When the scheduler tries to schedule one pod, it first locates feasible nodes by looking at the schedulable resources on them. If no feasible node is able to identify for the lack of compute resources (e.g. CPU, memory), it identifies some pods - with certain preemption criteria - to reclaim their resources on a specific node, and nominate the node to the pod, which is not yet scheduled. After the preempted pods terminated and their resources have been released as achedulable, the next round of scheduling most likely would get the nominated node as feasible, and the pod likely will be assigned to the node.

The preemption is only invoked when no feasible node can be found; it only affect one node, preempting some pods with lower priority on that node. Being reactive and confining in such a small scope makes sense for regular pod scheduling. However, under some circumstance, we may need another mechanism that is much more aggressive.

Recently it comes to the attention the scheduling of workloads in huge number: user issues a batch request of pods, anticipating the scheduler to schedule them as soon as possible. When the schedulable resources are insufficient for all the batch pods, it is more efficient to preempt more pods on more nodes to reclaim adequately for all the pods, instead of preempting on nodes one by one.

This kind of "batch preemption", is not totally new; [volcano scheduler](https://github.com/volcano-sh/volcano/blob/f203e26c357cebdacfe528a2269aeafb6655e418/pkg/scheduler/actions/preempt/preempt.go#L238) preempts tasks(the unit of volcano scheduling) until enough is reclaimed. Volcano preempt has 2 issues:

1. it cannot preempt pods, which are more general workload units;
1. it presents all-or-nothing semantic.