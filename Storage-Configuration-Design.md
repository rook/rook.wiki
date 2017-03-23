## Introduction
This is a design document for features in Rook related to allowing a user to specify what storage resources in the Kubernetes cluster are allowed to be used by Rook and how those resources should be used.

## Goals
* User should be able to specify
  * which nodes are OK to be included in the storage cluster
  * which devices on a node are OK to be included in the storage cluster
  * which directories on a node are OK to be included in the storage cluster
  * the underlying ceph OSD store format for each storage resource (Filestore or Bluestore)
  * how metadata (journals, write ahead logs (WAL), databases) is laid out across the storage resources
  * CRUSH related information about each storage resource (physical location, storage type)
* Automate some portion (storage resource discovery?) of this so the user does not have to manually type/specify every last storage resource in the cluster

### Related Issues
The following issues are related to this design:
* https://github.com/rook/rook/issues/399
* https://github.com/rook/rook/issues/397
* https://github.com/rook/rook/issues/433
* https://github.com/rook/rook/issues/454

### Out of Scope
The following issues are related, and may even be touched on in this design document, but are out of scope for any short-term implementation:
* Ability to specify scheduling of other resources in the cluster (e.g. monitors)
  * https://github.com/rook/rook/issues/470
* Privileged disk preparation phase vs unprivileged OSD runtime
  * https://github.com/rook/rook/issues/400
  * https://github.com/rook/rook/issues/82


## Resources
The following links are useful for background information in this design document:
* [Labels and Selectors](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/)
* [Assigning Pods to Nodes](https://kubernetes.io/docs/user-guide/node-selection/)
* [Replica Sets](https://kubernetes.io/docs/user-guide/replicasets/)
* [CRUSH Maps](http://docs.ceph.com/docs/master/rados/operations/crush-map/)

## Design

### Storage Node Set
In order to provide the new functionality described above, the [Cluster Third Party Resource (TPR)](https://github.com/rook/rook/blob/master/Documentation/k8s-tpr.md)
will be extended with new schema that allows a user to declaratively state which nodes should be included in the Rook storage cluster and how their individual storage
resources should be used.  Essentially, the Cluster TPR will have a new field that represents a list of each node in the cluster,
identified by the value of their `kubernetes.io/hostname` label.

`kubernetes.io/hostname` is fairly stable but may not be entirely immutable.  We could use `kubernetes.io/hostname` as a selector as a starting point, but in the future take in
`kubernetes.io/hostname` in the Cluster TPR spec from the user, but then assign that as a custom `rook.io/nodeName` label under the covers, using that as the `nodeSelector` in the pod spec
instead.  That value can be immutable and the pod will always be scheduled on the same node.

### Node Configuration
Each storage node identified in the Cluster TPR will have a set of fields to further specify how the node's storage resources should be
configured for an OSD's consumption.  Configuration options will be available at the cluster wide level, the host level and the individual device level.
As an example for host level config, a user can specify to use all disks matching a particular regex filter and that all those disks should
use Filestore.  Additionally, specific devices and directories can be explicitly declared along with the "storage resource level" config
that will apply only to that specific resource (e.g., device sda should use Bluestore).

### Example Cluster TPR Spec
Below is a visual example of a multi node cluster where the user has specified some details for how to use storage on some nodes, but is also using default values for other nodes/devices by
not specifying anything for them.  Some of the schema/terms have not been introduced yet, but this example Cluster TPR spec will help visualize the configuration options described
further in this document.
```
apiVersion: rook.io/v1beta1
kind: Cluster
metadata:
  name: my-rook
spec:
  namespace: rook
  version: latest
  hosts:
  - node1
    useAllDevices: false
    devices:
    - name: sda
      store: bluestore
    - name: sdb
      store: filestore
    directories:
    - path: /tmp/rook-data
  - node2
    deviceFilter: ^sd.        # use all devices starting with "sd" on the node
    deviceStore: bluestore    # use bluestore for all devices on the node
  - node3
    useAllDevices: true
    location: "root=default,zone=1,hostgroup=HG1"  # CRUSH location information
  - node4
    metadataDevice: nvme01    # use device nmve01 for all OSD metadata and use sda/sdb for data
    devices:
    - name: sda
      store: bluestore
    - name: sdb
      store: bluestore
```

### Node Label Support
Another alternative to the above example where all storage configuration is specified in the Cluster TPR would be to use storage labels on nodes that
the user sets.  When the Rook operator sees labels on nodes in the cluster that it understands from the `rook.io` prefix, it will enable the configuration
specified by those labels.  For example, a user could enable storage devices for Rook on `node1` with the following command:
```
kubectl label nodes node1 rook.io/devices=sda,sdb,sdc
```
The operator can watch for changes in labels via the Kubernetes API and then enable the specified config to reach the state desired by the user.

While we plan to support using labels to specify storage configuration in the cluster, we will focus on Cluster TPR config first because of the better
experience that provides and then focus on node label support in a later milestone.

### Translating Cluster TPR to Kubernetes Objects
Once the user has specified how they want their storage resources to be used by Rook, the Rook operator will need to translate this
specification into objects that the Kubernetes runtime can manage.  The bulk of this translation will be that for each storage node specified
in the cluster TPR, a pod spec with a `nodeSelector` will be created.  The `nodeSelector` will specify the `kubernetes.io/hostname`
label that must be matched, ensuring that the pod is scheduled on that one specific node:
```
apiVersion: v1
kind: Pod
metadata:
  name: osd-0cwb9
  labels:
    app: osd
    rook_cluster: rookcluster
spec:
  containers:
  - name: rook-osd
    image: quay.io/rook/rookd:latest
  nodeSelector:
    kubernetes.io/hostname: node1
```

All other configuration, such as specific devices to include and what Ceph OSD store format they should use, will continue to be passed as
arguments to the `rookd` container running in the pod, just as we do today.  This will allow much of OSD daemon code that preps disks and
creates/registers/runs the OSD to remain unchanged.

Scheduling a pod to specific nodes does not address managing the pod's life cycle though, as stated in the [Kubernetes Services guide](https://kubernetes.io/docs/user-guide/services/):
> Kubernetes Pods are mortal. They are born and when they die, they are not resurrected.  

Therefore, we need a higher level controller to watch and manage the pod.  Currently, the Rook operator uses a `DaemonSet` to deploy OSDs
to all machines in the cluster.  This does a good job of monitoring the life cycle of the OSD pods, however a big shortcoming in `DaemonSets`
with respect to this proposed design is that the pod template spec must be the same for all OSDs in the `DaemonSet`, which essentially enforces
the usage of a homogeneous cluster.  We want to support heterogeneous clusters where each node can have different devices, so each node
would need the ability to have a different OSD pod spec.

One possibility would be to put a `ReplicaSet` on top of each OSD pod with a desired replica count of 1.  Since the pod spec has a `nodeSelector`,
the `ReplicaSet` with 1 replica would essentially force the pod to stay on the specified node and also manage its life cycle appropriately:
```
apiVersion: extensions/v1beta1
kind: ReplicaSet
metadata:
  name: osd
  labels:
    app: osd
    rook_cluster: rookcluster
spec:
  replicas: 1
  template:
    metadata:
      labels:
        app: osd
        rook_cluster: rookcluster
    spec:
      containers:
      - name: rook-osd
        image: quay.io/rook/rookd:latest
      nodeSelector:
        kubernetes.io/hostname: node1
```

**TBD:** Is a `ReplicaSet` with replica count 1 managing an OSD pod with a `nodeSelector` the right design? This pattern feels a little clumsy, so I am open to discussion on other possible designs.

#### Selectors for Other Pod Types
Similar to how we have described using a `nodeSelector` for OSDs, a similar pattern could be used for pods of other types, such as monitors.
A user may want a monitor to run on a particular node.  That would be possible by allowing the user to specify in the Cluster TPR that a
particular node or set of nodes should have a monitor scheduled on it.  When the Rook operator is creating a pod spec for the monitor, a `nodeSelector` can
be added that ensures the monitor pod will get scheduled to the desired node.  To manage the monitor's life cycle, we could use a similar
pattern to OSD pods where the monitor pod is managed by a `ReplicaSet` with replica count 1.  This pattern could also be extended to other
pod types such as RGW.

Alternatively, since non-OSD pods are (relatively) stateless, a different design could be used that allows those pods to move around the cluster.
Instead of the pod `nodeSelector` using a specific node via the `kubernetes.io/hostname` label, a user could apply a label to all nodes that are
allowed to run specific Rook components.  For instance, the user could apply this label to allow both Monitor and RGW pods to run on node1:
```
kubectl label nodes node1  rook.io/allowedComponents=mon,rgw
```
When a selector for this label (using set matching) is combined with a replica set of a size greater than 1, it becomes a
Kubernetes scheduler decision about which specific nodes end up with mons.  Anti-affinity could be used here to ensure more than 1 mon does not get
scheduled on the same host.

### Default Values
If the user does not specify any settings for a storage node in the Cluster TPR, the following default settings will be used:
* No devices on the node will be used for storage
* A directory at `/var/lib/rook` will be used for storage
* Filestore will be the backing Ceph OSD store

### CRUSH Map and Node Location
Cluster topology, or the physical location of machines within the context of the admin's data center(s), is important information that
influences object placement via CRUSH.  However, it is a property of a node that we cannot discover automatically, in contrast to how
we can easily discover a node's devices and their capabilities.  Therefore, we must rely on location information to be specified by the
user in the Cluster TPR.

The default CRUSH map definition from Ceph that uses 10 bucket types is no more overhead for us to maintain than defining custom bucket types
and the default is something users of Ceph are already familiar with.  Furthermore, it saves us coding effort to use the default because
the operator can skip creating a custom CRUSH map.  Therefore, I think using the default 10 layer map is acceptable.

In the Cluster TPR, the user can describe location information for each device specified.  As OSDs are added to the CRUSH map by the operator,
the user specified location information will be included, along with a normalized (by size) weight value.  This will result in a CRUSH map with
appropriate information to store objects with a uniform distribution across potential failure domains.

### Usage of hostPath Volumes
The operator currently starts mon and OSD pods always in an `emptyDir`. The life cycle of this directory will be the same as the pods. If the pods go away and are created again by Kubernetes, all local data or metadata will be lost for the mon or OSD. The operator should expose the ability to specify a `hostPath` for the data directory. This means that a directory on the host is created for the generated config files, and data can be stored here for the osd.  This matches nicely with the existing `--dath-dir` argument that the Rook daemons accept.  Some guidelines for how `hostPath` will be used.

* Not necessary for test deployments where there is no risk of data loss.
* We likely should use it by default for the config dir (`/var/lib/rook`) only when devices are specified. Then the config dir will have the same lifetime as the devices.
* Always used for OSD directories (except with the default `/var/lib/rook`)
* Recommended for production since the data will not die with the pod
* Will be replaced by a "local storage" initiative in sig-storage, but will be a similar concept

### Kubelet Node Labels
The Kubelet can be fed a set of node labels that it will then register for the node it is running on:
```
--node-labels mapStringString <Warning: Alpha feature> Labels to add when registering the node in the cluster.  Labels must be key=value pairs separated by ','.
```
https://github.com/kubernetes/kubernetes/blob/master/pkg/kubelet/kubelet.go#L900  
https://kubernetes.io/docs/admin/kubelet/  

Once these labels are assigned/registered to the node, the Rook operator can query for them and enable the storage config specified by the labels, just the same
as if the user had specified the same config in the Cluster TPR itself.

**TBD:** The supported schema for storage config via node labels

### Automating the Experience
The Rook codebase has existing logic for discovering all devices and their capabilities (size, type, partitions, etc.).  It would be a better experience if this automatically discoverable
information could be utilized as opposed to making the user type in every individual host/device in the Cluster TPR (think of a 100+ node cluster).  I see 2 potential paths that are not necessarily mutually exclusive:
1. The Rook operator could generate a Cluster template (filled in with discovered devices) that could be used as a starting point for the admin to further fine-tune the config of the Cluster TPR. 
1. We can define a set of "Policies" that the user can specify regarding how available storage in the Cluster can be used.  These policies could be specified in the Cluster TPR
which would then guide the operator's decisions about OSD creation and deployment.

**TBD:** It feels like "policies" are the right way forward here instead of a clunky Cluster TPR auto generation feature, but these policies need to be carefully thought through and designed.

## Implementation Phases/Ordering
* v0.4
  * Cluster TPR schema for nodes/devices/directories
  * Operator creating OSD pod specs to match desired Cluster TPR values
  * Filestore on Devices
  * CRUSH map creation/population
* Later milestones
  * Selectors/labels for other component types (e.g. mons, RGW)
  * hostPath policies and granularity
  * Storage configuration via user specified Node labels (would also enable Kubelet node label support)
  * Cluster storage "policies" to automate storage configuration
  * Improve upgrade story for Rook, including separating each OSD into its own pod