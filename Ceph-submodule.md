Rook includes ceph as a git submodule. The submodule points to the following repo https://github.com/rook/ceph. This wiki page captures a set of guidelines and policies for maintaining this fork.

Our goal is to keep the fork mostly in sync with upstream Ceph (https://github.com/ceph/ceph). All changes to Ceph should go upstream, and only changes that are specific to Rook scenarios should diverge. Since Rook uses an embedded version of Ceph (libcephd) we expect the divergence to be minimal and related to build issues mostly.

The `master` branch in rook/ceph will match what is in ceph/ceph and be update frequently. The `rook` branch will contain whatever the submodule in rook/rook points to. Note this will most likely be a forced push.
 
As we pickup new changes to ceph from upstream we expect that there will be numerous rebases that happen before we settle on the correct set of changes. As a result the `rook` branch in rook/ceph will be force pushed and its history will likely change. However, any prior submodule reference from rook/rook must continue to work, and we will use the following flow to ensure that.

In rook/ceph, if you plan to make changes that involve a rebase first do the following:

```
git branch rook20161208 rook
```

This will create a new branch called `rook20161208` (the convention is `rookYYYYMMDD[-digit]`) at the last known commit referenced from the submodule in rook/rook. The new branch will keep the reference alive and enables us to revisit it for hotfixes if needed.

Now make your changes in `rook` including any rebases necessary. Push your changes up to rook/ceph and update the submoudle reference as usual.

This admittedly odd workflow is suited for our scenarios as we often change things around when picking up ceph changes, merge PR into rook/ceph before they go upstream, and reduce the amount of conflicts we need to deal with.

If you are making changes that do not involve a rebase, then keep the `rook` branch as is and add your changes to it.

## Helpers

Here's a script to list all the known submodule commit hashes in rook/rook.

```
commits=$(git log --pretty=oneline --raw --no-abbrev --submodule=log ceph | grep '^:' | cut -d' ' -f4)
for c in ${commits}; do
    # ignore the first commit we used to branch the submodule
    if [[ "$c" == "c4da56d0cbfcd75e37be29dd4853b23487a3526f" ]]; then
        continue
    fi
    if $(cd ceph; git show $c > /dev/null 2>&1); then
        b=$(cd ceph; git branch --contains $c | tr -d "* ")
        if [[ $b != "" ]]; then
            echo ceph submodule reference $c is in branches $b
        else
            echo ceph submodule reference $c exists but not part of a branch
        fi
    else
        echo ceph submodule reference $c is MISSING
    fi
done

```

