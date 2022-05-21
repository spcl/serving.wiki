# Problem: It is not possible to perform deletion as an atomic/single step.
Because of this there likely will be a need for a distributed lock or other fault tolerance mechanism.

## 1. Deletion by setting deletion costs + down scaling
Steps:
 1. GC reads the current scale (from the ReplicaSet)
 2. For each node that reports deletion the deletion cost is set to the minimum
 3. A new scale is calculated (i.e. current - numDeleted) and applied

Problems:
 1. Kubernetes will delete pending pods before ready pods with minimum deletion cost, which means if a pod was created too close to other pods being deleted the new pod will be deleted. The fix for this could be simply waiting until there are no pending pods, but that is still not atomic and there may not be such a period for a long time
 2. Consider this scenario: Currently there are 8 pods and 2 are reporting as deletable. The gc reads the current scale (8) and stores it. Then it patches the deletion costs of the 2 pods. While, this is occuring the PraaS control plane allocates 4 more pods. When the gc is done it calculates the scale it thinks should be, which will be 6 (8-2) and sets the new scale. Correct behaviour would be a scale of 8-2+4=10, but we got 6.

## 2. Deletion by delete plus downscale
Steps (for each pod):
 1. GC deletes pod.
 2. Kubernetes will replace it with a new one.
 3. GC sets a new scale that is smaller, which will trigger kubernetes to delete the new pod it just created (since it will still be pending and the youngest pod).

Problems:
 1. We are still relying on reading and setting a new scale so problem 2. from above applies.
 2. Relying on observed Kubernetes behaviour and timing, so that when downscaling the pod that was just created is destroyed (and not some other pod). This is especially problematic in distributed scenario if messages can get stuck.

## 3. Delete ReplicaSet while maintaining pods, delete pods, recreate ReplicaSet.
This was not tested yet it's just a theory. According to the kubernetes description of ReplicaSets ([Working with ReplicaSets](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)) it's possible, but I don't know how knative would react.
Steps:
 1. Delete ReplicaSet while maintaining Pods
 2. Delete selected Pods
 3. Recreate ReplicaSet

Problems:
 1. Not known if this can work (knative side)
 2. Can the PraaS control plane deal with the ReplicaSet disappearing?

If this can work and the allocation of the new pods simply just fails if the ReplicaSet disappears then this could potentially be an implicit distributed lock.

## 4. Merge gc and PraaS control plane
If these two components are merged synchronization becomes less of an issue (a local one) and only component changes the number of replicas.
