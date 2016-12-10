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

There's a script in `build/ceph-submodule-check` that can help check that all references are alive. From the master branch run:

```
> build/ceph-submodule-check 
ceph submodule reference 49fdbcfdbbe6afa6cc0447c49fa2d61465507a89 is in branches rook20161208
ceph submodule reference 5e221dbee418242fa07f16315cf44d5f8d69632b is in branches rook20161208
ceph submodule reference e62bc8f1bab5bd95b1486a7b856a275f70e4e10e is in branches rook20161202
ceph submodule reference dc39f4b4f761f5eb5b22cc3802331345f432e2f9 is in branches rook20161202
ceph submodule reference 1d0c72e293c1bc68334f56c6132a9c80140350b8 is in branches rook20161130
ceph submodule reference 949e02e7af4ab140e207a25baabeb90e6c06553c is MISSING
ceph submodule reference 137d2718d89128f23387ca15aefdb22bdc175a64 is MISSING
ceph submodule reference dc578817ca6d169e2225f1ec9428942668f46a8c is MISSING
ceph submodule reference 8953972151cae60be4999ba4896f78fc358b1150 is MISSING
ceph submodule reference 763750b0f06f6e27b976853bfe314aa555757e61 is MISSING
ceph submodule reference 47b199109bbff1db37ddff9461652e30d79df330 is MISSING
ceph submodule reference d2088b133b2a29a6c1efb22072016ee3268ca3df is MISSING
ceph submodule reference 12209224c24f589fe0e4918052dbface874faff1 is MISSING
ceph submodule reference 0cbdba99b4ed85cfdf6d4eb8d6bd65013ed26c23 is MISSING
ceph submodule reference 56131a5545544369f2cfe5d3c43333082859d69b is MISSING
ceph submodule reference f1f1910c488036500abc19a36d22cfd7937741aa is MISSING
ceph submodule reference ad1f5e0c3d9679d1f46250497927112ccb72c9be is MISSING
ceph submodule reference 239cbebf96dba6c1532702b7a460937ed4ae6785 is MISSING
ceph submodule reference ccf17262cbaf4cb2795d4b6e72df6c175b504687 is MISSING
ceph submodule reference b7ce5af680249349a76d79ccf54ff568a736757c is MISSING
ceph submodule reference d536828eaafa3866e0aaaee703ae0f54dc66ea91 is MISSING
ceph submodule reference d43b87b16610f5278da38953f4bffa03fb788b17 is MISSING
```
