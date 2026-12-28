# Glance (Image)

Glance is the OpenStack Image service. It discovers, registers and delivers the disk images that instances boot from.
Images can be stored on a local filesystem or on backends such as Swift or Ceph.

Glance supports several disk formats, such as `qcow2`, `raw` and `iso`. For instances, use a **cloud image**: a
pre-installed operating system image that configures itself on first boot with cloud-init. Installer ISOs require a
manual installation and are rarely what you want.

DevStack already includes a small CirrOS test image. The example below adds Ubuntu Server 22.04 LTS (Jammy Jellyfish)
from the official [Ubuntu cloud images](https://cloud-images.ubuntu.com/jammy/current/):

```bash
wget https://cloud-images.ubuntu.com/jammy/current/jammy-server-cloudimg-amd64.img
```

Make sure the image architecture matches your compute hosts. A DevStack VM on a regular PC is `amd64` (x86_64).

## Creating an image

**Dashboard:** Project > Compute > Images > Create Image. Select the file, set the format to **QCOW2**, and optionally
set the minimum disk and RAM the image requires.

**CLI:**

```bash
openstack image create \
  --file jammy-server-cloudimg-amd64.img \
  --disk-format qcow2 \
  --container-format bare \
  --min-disk 10 \
  --public \
  ubuntu-22.04

openstack image list
openstack image show ubuntu-22.04
```

Next: [Neutron](07-neutron.md)
