The Rook project is just getting started and is in pre-alpha state. We are tracking a few roadmap items in three buckets.

### Short-term

- Documentation
- Improved logging
- Authentication and Role-based User Management
- More Automation
  * Automatic management of placement groups
  * Update to CRUSH maps and geo-distribution
  * Scaling embedded etcd
  * Automatic OSD rebalancing

### Medium-term

- Run Rook inside Docker Swarm
- Instrumentation (though Prometheus)
- Events
- Multiple OSDs in the same process -- this work is also relevant to different parts of Ceph

### Long-term / Wish-list

- Replace MON functionality with etcd -- at its heart the MON is just a distributed KV store. There is a fair amount of duplication with etcd which is used extensively in Rook. In discussion with the Ceph team, there is a lot more work involved here beyond just swapping out a distributed KV store. Its not clear if the [high] cost of removing MONs can be justified.
