## Note
- `LVMCluster` selects the disk by path (`/dev/disk/by-path/virtio-pci-0000:00:0d.0` in `lvm-cluster-instance.yml`). Adjust it for your cluster.

### Finding the disk path on the SNO cluster

Run these on the node (replace `<node>` with the name from `oc get nodes`):

```bash
# get node name
oc get nodes

# List block devices; pick an empty disk without partitions/mountpoints (not the root disk)
oc debug node/<node> -q -- chroot /host lsblk -o NAME,SIZE,TYPE,FSTYPE

# Map the device (e.g. vdb) to its stable by-path name
oc debug node/<node> -q -- chroot /host ls -l /dev/disk/by-path/
```

Use the matching `/dev/disk/by-path/...` entry (without a `-partN` suffix) under `deviceSelector.paths` in `operators/lvm/lvm-cluster-instance.yml`.
(`virtio-pci-0000:00:0d.0 -> ../../vdd` --> `/dev/disk/by-path/virtio-pci-0000:00:0d.0`)
The disk must be unused; LVMS wipes it.
