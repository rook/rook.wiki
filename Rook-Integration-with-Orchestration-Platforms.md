Rook currently implements its own orchestration engine based on etcd. This was a conscious design decision from the early days. The reasoning for implementing our own orchestration was to avoid adding a dependency of Rook on a particular orchestration platform. We wanted the flexibility to be the storage solution for any and all platforms. As a single Go binary that was cluster-aware, we could provide a scalable software-defined storage solution for any cloud-native application. But what has become obvious is that by providing a solution that runs everywhere, the solution is not optimized for any platform. Without deep integration with a platform, it remains as an outsider that doesn't integrate well to provide a complete solution. 

The time has come for deeper integration of Rook with other orchestration platforms. By deeply integrating with an orchestration platform, there will be many advantages that will take Rook to the next level.
- Rook will be a first-class citizen of the platform rather than running on the side as an awkward third wheel
- Apps written for a platform will integrate more naturally with Rook
- The platform can take care of resource management, rolling upgrades, and many other features that Rook orchestration will not have to worry about

A pluggable orchestration design will be implemented so that the deep integration can be accomplished with all major orchestration platforms. The first platform Rook will integrate with is Kubernetes. In the future it could also be integrated with Mesos, Docker Swarm, or other platforms by the community. 

Rook will still support its own simple orchestration engine for scenarios where another orchestration platform is not available. However, this basic orchestration will only be available to simplify development and does not have plans to be made production-ready. 

# Kubernetes Integration
So what does it look like to integrate Rook with Kubernetes? The patterns will all be well-known to k8s developers.

## Rook Operator
The Rook operator will provide the cluster-aware management of the storage platform. The logic of managing the Rook storage platform follow the design of a Kubernetes operator, similar to the etcd or prometheus operators. The operator will perform the following:
- Start and manage a deployment of the Rook RESTful API service
- Start and manage pods that form a Ceph monitor quorum. Wait for quorum before continuing with deployment of the OSDs.
- Start and manage pods that run Ceph OSDs on each storage node in the cluster. This may be implemented with a daemon set that runs on all nodes with a label such as storage=rook
- Start and manage the Ceph object store (RGW) with a deployment including a replica set. As load changes, the number of replicas would change
- Start and manage the Ceph file system (MDS) as a deployment

## Desired State Changes
By default, the Rook operator will ensure that a healthy RADOS cluster is running (with Ceph Mons and OSDs). When the Rook user desires a change in the cluster to enable or disable functionality or otherwise configure the cluster:
- A Rook client calls an API on the API service. 
- The API service will set the desired state using a Kubernetes third party resource.
- The Rook operator watches for changes to the third party resources. When changed, the operator will make changes to the cluster as needed.

## Rook Daemons
The services started by the Rook operator will be started in the "rook" k8s namespace. The deployments or pods that run the daemons will all call into the same image. Think of it as Hyperrook similar to the Hyperkube where all the services are built into the same Go binary and image. The Rook daemons are already built into the same binary and simple container so this does not need to change. The container will accept arguments to instruct a daemon to run. 

### API Service
The API service provides the RESTful interface for configuration of the Rook cluster. When a client desires a configuration change, this is the API to hit. 

### Monitors
The Ceph Monitors will follow a pattern very similar to etcd members managed by the etcd operator. Pods will be managed directly for fine control over quorum members.

### OSDs
When the OSD container is started on a node, it will analyze the storage devices available and configure the devices with Bluestore or Filestore according to the command line parameters. The devices will be partitioned and OSDs initialized as determined locally for the node. A child process will be started for each OSD on the local node as Ceph does not currently support running multiple OSDs in the same process. In the future when multiple OSDs are supported in the same process we will not need to launch child processes. 

The OSD container will watch for added or removed devices and reconfigure the local OSDs as needed.

### RGW
When requested by an API call and its desired state set, the object store will be enabled and the RGW deployment will be started by the operator. RGW is stateless so multiple instances can be started behind a load balancer.

### MDS
When requested by an API call and its desired state set, the file system (CephFS) will be enabled and the MDS deployment will be started by the operator. Currently a single MDS is supported. When multiple MDS are supported, the operator will manage the partitioning of the file system namespace.
