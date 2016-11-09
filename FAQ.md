### Why the dependency on Ceph?
Ceph is awesome -- its the Linux of storage. We did not want to re-invent the wheel in terms of what it takes to write data durably to disk. Rook improves the usability of Ceph and innovates at the management and deployment level. We are working very closely with the Ceph team and our changes all go upstream.

### Why etcd?
Many of the operations we are trying automate are cluster wide. Etcd is a great fit for storing configurations, service discovery and coordinating operations.


