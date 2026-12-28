# Nova (Compute)

Nova is the OpenStack Compute service. It provides on-demand, massively scalable compute resources by creating and
managing virtual machines, called instances. Its components communicate through a message queue, which allows each of
them to scale independently.

Its main components are:

| Component | Role |
| --- | --- |
| `nova-api` | Receives and validates API requests |
| `nova-scheduler` | Decides which compute host runs each instance |
| `nova-conductor` | Mediates database access and coordinates long-running tasks |
| `nova-compute` | Runs on each compute host and drives the hypervisor (such as KVM) |
| Placement | A separate service that tracks the resources available on each host |

Launching an instance brings together several resources: a security group, a key pair, a flavor, an image and a
network. This page covers them in that order.

## Security groups

Security groups are sets of firewall rules applied to an instance's ports. Rules can allow incoming (ingress) or
outgoing (egress) traffic, by protocol (TCP, UDP, ICMP), port and source address. By default, a security group allows
all outgoing traffic and blocks all incoming traffic.

**Dashboard:** Project > Network > Security Groups > Create Security Group.

![Create Security Group dialog](images/nova-create-security-group.png)

Then select **Manage Rules** > **Add Rule**. Horizon offers predefined rules for common protocols such as SSH and
ICMP.

![Add Rule dialog](images/nova-add-security-rule.png)

**CLI:** create a security group that allows SSH from a given address and ping from anywhere:

```bash
openstack security group create my-security-group

openstack security group rule create --ingress --protocol tcp --dst-port 22 \
  --remote-ip 192.168.0.6/32 my-security-group

openstack security group rule create --ingress --protocol icmp my-security-group

openstack security group list
openstack security group rule list my-security-group
```

## Key pairs

Instances created from cloud images do not allow password logins. Access is through SSH with a key pair: the public
key is injected into the instance at boot, and you keep the private key.

**Dashboard:**

- **Create a key pair:** Project > Compute > Key Pairs > Create Key Pair. Horizon generates the key pair and your
  browser downloads the private key. It cannot be downloaded again, so store it safely.
- **Import an existing public key:** Project > Compute > Key Pairs > Import Public Key, then paste or select your
  public key file.

![Import Public Key dialog](images/nova-import-key-pair.png)

**CLI:** import the public key from your machine:

```bash
openstack keypair create --public-key ~/.ssh/id_rsa.pub my-key
openstack keypair list
openstack keypair show my-key
```

If you do not have a key yet, create one first with `ssh-keygen -t ed25519`.

## Flavors

Flavors define the vCPUs, RAM and disk size of an instance. DevStack creates a set of default flavors (`m1.tiny`,
`m1.small`, `m1.medium` and so on). Managing flavors requires the `admin` role.

**Dashboard:** Admin > Compute > Flavors > Create Flavor.

![Create Flavor dialog](images/nova-create-flavor.png)

**CLI:** when creating a flavor, decide whether it is public or restricted to specific projects:

```bash
openstack flavor create --private --project my-project \
  --vcpus 2 --ram 2048 --disk 20 my-flavor

openstack flavor list
openstack flavor show my-flavor
```

## Instances

With the resources above in place, you can launch an instance.

**Dashboard:** Project > Compute > Instances > Launch Instance. Complete the tabs of the wizard; those marked with an
asterisk are required:

| Tab | What to select |
| --- | --- |
| Details | Instance name and count |
| Source | Boot source **Image**, then the image (for example `ubuntu-22.04`) |
| Flavor | A flavor large enough for the image's minimum disk and RAM |
| Networks | The private network (for example `my-network`) |
| Security Groups | The security group created above |
| Key Pair | The key pair created or imported above |

![Key Pair tab of the Launch Instance wizard](images/nova-launch-key-pair.png)

Select **Launch Instance** and wait for the status to change to **Active**. The instance receives a fixed IP address
from the private network.

**CLI:**

```bash
openstack server create \
  --image ubuntu-22.04 \
  --flavor my-flavor \
  --network my-network \
  --security-group my-security-group \
  --key-name my-key \
  my-instance

openstack server list
openstack server show my-instance
```

## Floating IPs

An instance on a private network cannot be reached from outside it. A floating IP is an address from the external
network that is mapped to the instance's private address, making it reachable from your local network. Floating IPs
can also be moved from one instance to another, for example to replace a failed server without changing its public
address.

**Dashboard:**

1. Go to Project > Network > Floating IPs and select **Allocate IP to Project**. Choose the external network (`public`)
   as the pool.
2. Select **Associate** next to the new address and choose the instance's port.

**CLI:**

```bash
openstack floating ip create public
openstack server add floating ip my-instance <FLOATING_IP>
```

`openstack floating ip create` prints the allocated address in the `floating_ip_address` field.

## Connecting to the instance

Check connectivity and log in with your private key. Ubuntu cloud images use the `ubuntu` user:

```bash
ping <FLOATING_IP>
ssh -i ~/.ssh/id_rsa ubuntu@<FLOATING_IP>
```

If the connection fails, check that the instance's security group allows SSH (TCP port 22) and ICMP, and that the
network is connected to a router with an external gateway. The **Network Topology** page in Horizon helps to spot
missing links.

Next: [Swift](09-swift.md)
