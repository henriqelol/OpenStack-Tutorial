# Introduction

OpenStack is an open-source cloud computing platform for building and operating private and public
Infrastructure-as-a-Service (IaaS) clouds. It turns a pool of physical servers, storage and network equipment into
on-demand virtual machines, networks and volumes that users can request through an API, a command-line client or a
web dashboard.

OpenStack is not a single program but a collection of services, each responsible for one part of the cloud. A user who
needs a virtual machine, for example, relies on several of them working together:

- **Identity (Keystone)** authenticates the user and authorizes the request.
- **Image (Glance)** provides the operating system image the machine boots from.
- **Compute (Nova)** schedules and runs the virtual machine.
- **Networking (Neutron)** connects it to a network and gives it an IP address.
- **Block Storage (Cinder)** and **Object Storage (Swift)** provide persistent storage.

Each service exposes its own API, so you deploy only the services you need. The
[Components](03-components.md) page gives an overview of the core services and how they interact.

## About this guide

This guide uses [DevStack](https://docs.openstack.org/devstack/latest/), a set of scripts that deploys a complete
single-node OpenStack environment for development and learning. It is the simplest way to explore OpenStack, but it is
not suitable for production. Production clouds are deployed across multiple servers with tools such as
[Kolla-Ansible](https://docs.openstack.org/kolla-ansible/latest/) or
[OpenStack-Ansible](https://docs.openstack.org/openstack-ansible/latest/).

Beyond learning, DevStack is also the standard environment for contributing to OpenStack itself. See the
[DevStack documentation](https://docs.openstack.org/devstack/latest/#profit) for next steps.

Next: [Installation](02-installation.md)
