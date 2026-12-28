# Neutron (Networking)

Neutron is the OpenStack Networking service. It provides "network connectivity as a service" between interfaces
managed by other OpenStack services, such as instances. Users can create their own networks, subnets and routers, and
control traffic with security groups.

DevStack creates two networks by default: `private`, a project network, and `public`, an external network used for
floating IPs. The steps below build a new private network and connect it to the external network through a router.

```mermaid
flowchart LR
    I[Instance] --- S[my-subnet<br/>10.9.7.0/24]
    S --- R[my-router]
    R --- P[public<br/>external network]
```

## Creating a private network

**Dashboard:** Project > Network > Networks > Create Network. Fill in the **Network**, **Subnet** and **Subnet
Details** tabs.

![Create Network dialog](images/neutron-create-network.png)

**CLI:** create the network, then a subnet on it:

```bash
openstack network create my-network
openstack subnet create --network my-network --subnet-range 10.9.7.0/24 my-subnet
```

## Creating a router

**Dashboard:** Project > Network > Routers > Create Router. Select `public` as the **External Network** to give the
router a gateway.

![Create Router dialog](images/neutron-create-router.png)

**CLI:**

```bash
openstack router create my-router
openstack router set --external-gateway public my-router
```

## Connecting the network to the router

**Dashboard:** Project > Network > Routers > select the router > Interfaces > Add Interface, then select the subnet.

![Add Interface dialog](images/neutron-add-interface.png)

**CLI:**

```bash
openstack router add subnet my-router my-subnet
```

Verify the result:

```bash
openstack router list
openstack router show my-router
openstack subnet show my-subnet
```

Instances on `my-network` can now reach the external network through the router. To reach them from outside, assign
a floating IP, as described in [Nova](08-nova.md#floating-ips). The **Network Topology** page in Horizon shows how the
pieces are connected.

Next: [Nova](08-nova.md)
