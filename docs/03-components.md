# Components

OpenStack is a set of services, each responsible for one part of the cloud, that communicate with each other through
APIs. You do not need all of them: a minimal working cloud uses Keystone, Glance, Nova, Placement and Neutron.

| Service | Project | Purpose | AWS equivalent |
| --- | --- | --- | --- |
| Identity | [Keystone](05-keystone.md) | Authentication, authorization, projects, users and the service catalog | IAM |
| Image | [Glance](06-glance.md) | Stores and serves the disk images used to boot instances | AMI |
| Compute | [Nova](08-nova.md) | Creates and manages virtual machines (instances) | EC2 |
| Networking | [Neutron](07-neutron.md) | Networks, subnets, routers, floating IPs and security groups | VPC |
| Block Storage | [Cinder](10-cinder.md) | Persistent volumes that can be attached to instances | EBS |
| Object Storage | [Swift](09-swift.md) | Containers and objects accessed through an HTTP API | S3 |
| Orchestration | [Heat](11-heat.md) | Deploys complete stacks of resources from templates | CloudFormation |
| Dashboard | [Horizon](04-horizon.md) | Web interface for all of the services above | Management Console |

## How the services interact when launching an instance

```mermaid
sequenceDiagram
    participant U as User
    participant K as Keystone
    participant N as Nova
    participant G as Glance
    participant Ne as Neutron
    participant C as Cinder
    U->>K: Authenticate and receive a token
    U->>N: Create instance (image, flavor, network)
    N->>G: Fetch the image
    N->>Ne: Request a port and IP address
    N-->>C: (Optional) Attach a volume
    N-->>U: Instance is ACTIVE
```

The full list of OpenStack projects is available in the
[OpenStack project navigator](https://www.openstack.org/software/project-navigator/openstack-components#openstack-services).

Next: [Horizon](04-horizon.md)
