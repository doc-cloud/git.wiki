Cherry pick the following patch to add glv_simics lunch target:

```bash
$ cd device/intel/glenview
$ git fetch ssh://YOUR_SSID@android.intel.com:29418/a/bsp/device/intel/glenview refs/changes/00/529100/1 && git cherry-pick FETCH_HEAD
```