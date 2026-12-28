# Cinder (Block Storage)

Cinder is the OpenStack Block Storage service. It provides persistent volumes that can be attached to instances, much
like plugging a disk into a server. A volume keeps its data when it is detached or when the instance is deleted, and
can be attached to another instance later.

## Creating a volume

**Dashboard:** Project > Volumes > Volumes > Create Volume.

![Create Volume dialog](images/cinder-create-volume.png)

**CLI:** create a 1 GB volume:

```bash
openstack volume create --size 1 my-volume
openstack volume list
openstack volume show my-volume
```

## Attaching a volume to an instance

**Dashboard:** Project > Compute > Instances. In the instance's actions menu, select **Attach Volume**, choose the
volume and confirm.

![Attach Volume dialog](images/cinder-attach-volume.png)

**CLI:**

```bash
openstack server add volume my-instance my-volume
```

The volume status changes to **In-use**. Inside the instance, the new disk shows up as an additional block device:

```bash
lsblk
```

Before using it, create a filesystem and mount it:

```bash
sudo mkfs.ext4 /dev/vdb
sudo mount /dev/vdb /mnt
```

Check the device name in the `lsblk` output first; it may differ from `/dev/vdb`.

Next: [Heat](11-heat.md)
