** Work in Progress **

Rook maintains a fork of Ceph (https://github.com/rook/ceph). This wiki page captures a set of guidelines and policies for maintaining this fork.

## Overview

Our goal is to keep the fork in sync with upstream Ceph (https://github.com/ceph/ceph). All changes to Ceph should go upstream, and only changes that are specific to Rook scenarios should diverge. Since Rook uses an embedded version of Ceph (libcephd) we expect the divergence to be minimal.

## Versioning

Every version of Rook will be based on a specific version of Ceph. We typically will only use stable releases of Ceph and backport changes as needed.

## Branches

* The master branch will be kept in sync with upstream on a regular frequency.
* 