(loose comments by mike)

[write a 2nd update script], or add the cherry-picks in the end of updates.sh script  
you need to use the classic way of cherry-picking, repopick can only pick from CM gerrit

example:

```
cd ${android}/device/semc/msm7x30-common
# Performance profiles: default to 'classic' values
git fetch http://legacyxperia.us.to:8080/LegacyXperia/android_device_semc_msm7x30-common refs/changes/16/16/6 && git cherry-pick FETCH_HEAD
```

note that you need to update refs/changes/*/*/x number to point to the patchset you want to pick if you push new patchsets on gerrit


UPDATE
new update script
http://legacyxperia.us.to:8080/#/c/18/