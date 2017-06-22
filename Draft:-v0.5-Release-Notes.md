The latest upstream contains the following changes since v0.4:

## Tools
- The client binary `rook` was renamed to `rookctl`
- The `rook-client` container is no longer built. Run the `toolbox` container for access to the `rookctl` tool.

## rookd Container 
- Based on Ubuntu instead of Alpine Linux
- Ceph **Luminous** is supported (will be the next LTS release soon) and **Kraken is no longer supported**
- Ceph tools are included
- No more embedded ceph (or any cgo) in the `rookd` binary
- Rook daemons shell out to the Ceph tools for all configuration

## Kubernetes Artifacts
- Names of the deployments, services, daemonsets, pods, etc are named more consistently:
  - rook-ceph-mon, rook-ceph-osd, rook-ceph-mgr, rook-ceph-rgw, rook-ceph-mds
- The ceph-mgr component is now run as required by Luminous
- Node affinity and Tolerations added to the Cluster TPR for api, mon, osd, mds, and rgw
- Each mon is managed with a replicaset
- Rook Operator Helm chart
- A ConfigMap can be used to override Ceph settings in the daemons

## Build
- No more git submodules
- External repos are pulled into the build containers
- Faster incremental builds based on caching