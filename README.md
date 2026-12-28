# OpenStack-Tutorial

![OpenStack](https://img.shields.io/badge/OpenStack-DevStack-ED1944?logo=openstack&logoColor=white)
[![License: CC BY 4.0](https://img.shields.io/badge/license-CC%20BY%204.0-lightgrey.svg)](LICENSE)

A hands-on introduction to OpenStack: from a local DevStack environment to creating networks, instances and volumes
through both the Horizon dashboard and the command line.

## About

OpenStack is a set of open-source services for building and operating private and public Infrastructure-as-a-Service
(IaaS) clouds. Its official documentation is comprehensive but can be hard to approach for beginners. This guide
follows a practical, step-by-step path through the core services, using a single-node test environment.

It is a learning resource, not a production deployment guide. For production, refer to the
[official OpenStack documentation](https://docs.openstack.org/).

## Contents

Follow the guides in order: set up the environment first, then work through each service.

| # | Guide | Covers |
| --- | --- | --- |
| 1 | [Introduction](docs/01-introduction.md) | What OpenStack is and what it is used for |
| 2 | [Installation](docs/02-installation.md) | Test environment with DevStack, Vagrant and VirtualBox |
| 3 | [Components](docs/03-components.md) | Overview of the core services and how they interact |
| 4 | [Horizon](docs/04-horizon.md) | The dashboard and its structure |
| 5 | [Keystone](docs/05-keystone.md) | CLI credentials, projects, users, groups and roles |
| 6 | [Glance](docs/06-glance.md) | Disk images |
| 7 | [Neutron](docs/07-neutron.md) | Networks, subnets and routers |
| 8 | [Nova](docs/08-nova.md) | Security groups, key pairs, flavors, instances and floating IPs |
| 9 | [Swift](docs/09-swift.md) | Object storage containers and objects |
| 10 | [Cinder](docs/10-cinder.md) | Block storage volumes |
| 11 | [Heat](docs/11-heat.md) | Orchestration (work in progress) |

## Requirements

A host able to run a virtual machine with at least 2 CPU cores (4 recommended), 8 GB of memory and 60 GB of disk, with
VirtualBox and Vagrant installed. The VM runs Ubuntu 22.04 or 24.04, as required by current DevStack releases. See
[Installation](docs/02-installation.md) for details.

## Repository structure

```
OpenStack-Tutorial/
├── docs/          # The guides, numbered in reading order
│   └── images/    # Screenshots used by the guides
└── legacy/        # Earlier material, kept for reference
```

## Legacy material

Earlier work, kept for historical reference. The versions and package repositories it relies on may no longer be
available.

| Material | Period | Contents |
| --- | --- | --- |
| [OpenStack Queens and Ironic](legacy/openstack-queens-ironic/README.md) | 2018–2019 | Manual, service-by-service installation on Vagrant/VirtualBox VMs (controller, compute and block nodes), including bare metal provisioning with Ironic |
| [Packstack on CentOS 7](legacy/packstack-centos7/README.md) | 2019 | All-in-one installation with Packstack (Rocky) |

## Further reading

- [OpenStack documentation](https://docs.openstack.org/)
- [DevStack documentation](https://docs.openstack.org/devstack/latest/)
- [OpenStack command-line client reference](https://docs.openstack.org/python-openstackclient/latest/)

## Roadmap

- Heat: a first orchestration template
- End-to-end examples, such as deploying a web application on the new cloud

## Contributing

Corrections, updated commands and new topics are welcome. Please open an
[issue](https://github.com/henriqelol/OpenStack-Tutorial/issues) or submit a pull request.

## License

This work is licensed under the [Creative Commons Attribution 4.0 International License](LICENSE) (CC BY 4.0). You
are free to share and adapt it, including for commercial purposes, as long as you give appropriate credit and indicate
if changes were made.
