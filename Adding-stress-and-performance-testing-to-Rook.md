`rados bench ...` is commonly used to characterize a Ceph cluster.  If a similar feature were built into Rook it would be as commonly used.

Rados bench is implemented by the `RadosBencher` class which in turn calls the `ObjBencher` class in `src/common/obj_bencher.cc`.

The proposal is to add a new rook command that is used in a similar way to `rados bench`, say, `rook bench`.  `rook bench` would make an RPC to the Rook cluster which would cause a `rookbenchmark` pod to be launched by Kubernetes.

`rookbenchmark` would run a version of `rookd` triggering a Go reimplementation of the `ObjBencher` class.  Such a pod could run on one, some, or all the nodes in the cluster.

Ideally the results would be logged to a file somewhere.  Unsure where that should be.  Perhaps to the yet-to-be-defined common cluster-wide log.

This simple approach has some weaknesses:
* Load generation is done on-cluster.
* It's unclear where to load the results.
