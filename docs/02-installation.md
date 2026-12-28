# Installation

This page sets up a single-node OpenStack test environment with DevStack, running inside a VirtualBox virtual machine
managed by Vagrant.

## Deployment options

OpenStack can be deployed in several ways. The most common are:

- **[DevStack](https://docs.openstack.org/devstack/latest/)**: scripts that deploy a complete OpenStack environment on
  a single machine. Easy to install and highly customizable, which makes it the best choice for learning and
  development. This guide uses DevStack.
- **[Packstack](https://github.com/redhat-openstack/packstack)**: an installer for Red Hat Enterprise Linux and
  CentOS-based systems, intended for proofs of concept and labs.
- **[Kolla-Ansible](https://docs.openstack.org/kolla-ansible/latest/)**: deploys OpenStack services as containers
  with Ansible, and is suitable for production.

> [!IMPORTANT]
> DevStack is meant for testing only. Production clouds use a distributed deployment across multiple physical
> servers, which is very different from the setup described here.

## Requirements

Install DevStack in a dedicated virtual machine, never on your main system. Recommended minimum resources for the VM:

| Resource | Minimum |
| --- | --- |
| CPU | 2 cores (4 or more recommended) |
| Memory | 8 GB |
| Disk | 60 GB |
| Operating system | Ubuntu 22.04 or 24.04 |

The host machine needs [VirtualBox](https://www.virtualbox.org/) and [Vagrant](https://developer.hashicorp.com/vagrant/install).

## 1. Install VirtualBox and Vagrant

On an Ubuntu host:

```bash
sudo apt update
sudo apt install -y virtualbox vagrant
vagrant --version
```

For other operating systems, or for a newer Vagrant version, follow the
[official installation instructions](https://developer.hashicorp.com/vagrant/install).

Install the `vagrant-disksize` plugin, which allows resizing the VM disk:

```bash
vagrant plugin install vagrant-disksize
```

## 2. Create the provisioning script

Create a working directory:

```bash
mkdir devstack && cd devstack
```

Create a file named `devstack-setup.sh` with the content below. Vagrant runs it as root when the VM is first created:
it creates the `stack` user, clones DevStack and writes its `local.conf` configuration file.

```bash
#!/usr/bin/env bash
set -euo pipefail

apt-get update
apt-get -y upgrade

# DevStack must run as a non-root user with passwordless sudo
useradd -s /bin/bash -d /opt/stack -m stack
chmod +x /opt/stack
echo "stack ALL=(ALL) NOPASSWD: ALL" > /etc/sudoers.d/stack

sudo -u stack git clone https://opendev.org/openstack/devstack /opt/stack/devstack

cat > /opt/stack/devstack/local.conf <<'CONF'
[[local|localrc]]
ADMIN_PASSWORD=CHANGE_ME
DATABASE_PASSWORD=$ADMIN_PASSWORD
RABBIT_PASSWORD=$ADMIN_PASSWORD
SERVICE_PASSWORD=$ADMIN_PASSWORD

HOST_IP=CHANGE_ME_HOST_IP
FLAT_INTERFACE=enp0s8
FLOATING_RANGE=CHANGE_ME_FLOATING_RANGE
FIXED_RANGE=10.11.12.0/24

# Object Storage (Swift)
enable_service s-proxy s-object s-container s-account
SWIFT_REPLICAS=1

# Orchestration (Heat) and its dashboard
enable_plugin heat https://opendev.org/openstack/heat
enable_plugin heat-dashboard https://opendev.org/openstack/heat-dashboard
CONF

chown -R stack:stack /opt/stack
```

Replace the placeholders before continuing:

| Placeholder | Value |
| --- | --- |
| `ADMIN_PASSWORD` | Password for the `admin` user, used to log in to the dashboard. It is also reused for the database, RabbitMQ and service accounts. |
| `HOST_IP` | The VM's IP address on your local network. You can leave the placeholder for now and set it in step 4, once the VM is running. |
| `FLOATING_RANGE` | A free range on your local network, in CIDR notation, used for floating IPs (for example `192.168.1.224/27`). |

Make the script executable:

```bash
chmod +x devstack-setup.sh
```

If anything is unclear, refer to the [DevStack configuration guide](https://docs.openstack.org/devstack/latest/configuration.html).

## 3. Create the virtual machine

In the same directory, create a file named `Vagrantfile`:

```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"
  config.disksize.size = "70GB"
  config.vm.hostname = "openstack"
  config.vm.network "public_network", bridge: "enp8s0"
  config.vm.provider "virtualbox" do |v|
    v.memory = 8192
    v.cpus = 4
    v.name = "openstack"
  end
  config.vm.provision "shell", path: "devstack-setup.sh"
end
```

Adjust these values to your host:

| Setting | Description |
| --- | --- |
| `bridge` | The host network interface to bridge to (`ip link` lists them). |
| `v.memory` | Memory allocated to the VM, in MB. 8192 is the minimum. |
| `v.cpus` | Number of vCPUs allocated to the VM. |

Start the VM and connect to it:

```bash
vagrant up
vagrant ssh
```

## 4. Run DevStack

Switch to the `stack` user:

```bash
sudo -iu stack
cd devstack
```

Find the VM's IP address on the bridged interface. This is the address you will use to reach the dashboard:

```bash
ip -4 addr show enp0s8
```

Set `HOST_IP` in `local.conf` to that address if you have not already, then start the installation:

```bash
./stack.sh
```

The installation takes from 20 to 40 minutes, depending on the host. When it finishes, it prints a summary similar to
the following:

![DevStack installation summary](images/devstack-finished.png)

Open the Horizon URL from the summary in your browser and log in with the `admin` user and the password you set in
`ADMIN_PASSWORD`:

![Horizon login page](images/horizon-login.png)

> [!NOTE]
> Horizon follows your browser's language settings, so some screenshots in this guide show the interface in
> Portuguese.

To check resource usage inside the VM:

```bash
free -h
```

## Notes

- The dashboard is reachable through the IP address of the bridged network interface.
- Prefer suspending the VM over shutting it down: a DevStack environment does not always come back cleanly after a
  reboot.

  ```bash
  vagrant suspend
  vagrant resume
  ```

Next: [Components](03-components.md)
