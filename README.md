# OpenStack-Tutorial

![OpenStack](https://img.shields.io/badge/OpenStack-DevStack-ED1944?logo=openstack&logoColor=white)
![Language](https://img.shields.io/badge/content-Portuguese%20(pt--BR)-009C3B)

A hands-on introduction to OpenStack, written in Brazilian Portuguese: from a local DevStack environment to creating
networks, instances and volumes through both the Horizon dashboard and the command line.

## About

OpenStack is a set of open-source services for building and operating private and public Infrastructure-as-a-Service
(IaaS) clouds. Its official documentation is extensive, but material in Portuguese remains scarce. This repository
collects my study notes in a practical, step-by-step format for Portuguese-speaking readers who are getting started.

It is not a replacement for the [official documentation](https://docs.openstack.org/), which should be the reference
for production deployments.

## Contents

The guides are meant to be followed in order: set up the environment first, then work through each service using the
dashboard and the CLI.

| # | Topic | Covers |
| --- | --- | --- |
| 1 | [Introduction](Conteudo/Introducao.md) | What OpenStack is and what it is used for |
| 2 | [Installation](Conteudo/Instalacao.md) | Test environment with DevStack, Vagrant and VirtualBox |
| 3 | [Components](Conteudo/Componentes.md) | Overview of the services and how they interact |
| 4 | [Horizon](Conteudo/Horizon.md) | The dashboard and its menu structure |
| 5 | [Keystone](Conteudo/Keystone.md) | Projects, users, roles and the service catalog |
| 6 | [Glance](Conteudo/Glance.md) | Disk images |
| 7 | [Neutron](Conteudo/Neutron.md) | Networks, routers and interfaces |
| 8 | [Nova](Conteudo/Nova.md) | Security groups, key pairs, flavors, instances and floating IPs |
| 9 | [Swift](Conteudo/Swift.md) | Object storage containers and objects |
| 10 | [Cinder](Conteudo/Cinder.md) | Block storage volumes and attaching them to instances |
| 11 | [Heat](Conteudo/Heat.md) | Orchestration (in progress) |

## Requirements

To follow the installation guide you need a host able to run a virtual machine with at least 2 CPU cores, 8 GB of
memory and 60 GB of disk, with VirtualBox and Vagrant installed. Current DevStack releases require Ubuntu 22.04 or
24.04 inside the VM.

## Legacy material

Earlier work, kept for reference. The versions and repositories it relies on may no longer be available.

| Material | Period | Contents |
| --- | --- | --- |
| [OpenStack Queens and Ironic](legado/openstack-queens-ironic/README.md) | 2018–2019 | Manual, service-by-service installation on Vagrant/VirtualBox VMs (controller, compute and block nodes), including bare metal provisioning with Ironic |
| [Packstack on CentOS 7](legado/packstack-centos7/README.md) | 2019 | All-in-one installation with Packstack (Rocky) |

## Further reading

- [OpenStack documentation](https://docs.openstack.org/)
- [DevStack documentation](https://docs.openstack.org/devstack/latest/)
- [OpenStack course, in Portuguese (YouTube playlist)](https://www.youtube.com/watch?v=deiPxC8SOZk&list=PL0zspxm7AK_DsypYjkFVEU7ZxPn5gReK)
- [OpenStack overview by GTA/UFRJ, in Portuguese](https://www.gta.ufrj.br/grad/15_1/openstack/index.html)
- [OpenStack tutorial on freeCodeCamp, in Portuguese](https://www.freecodecamp.org/portuguese/news/tutorial-do-openstack-administre-sua-nuvem-privada-curso-completo/)

## Roadmap

- Heat: a first orchestration template
- End-to-end examples, such as deploying a web application on the new cloud
- Update the installation guide for Ubuntu 22.04/24.04

## Contributing

Corrections, updated commands and new topics are welcome. Please open an
[issue](https://github.com/henriqelol/OpenStack-Tutorial/issues) or submit a pull request.
