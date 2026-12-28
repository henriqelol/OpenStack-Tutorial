# Horizon (Dashboard)

Horizon is the OpenStack web dashboard. It provides a graphical interface for users to access, provision and automate
cloud resources, and for administrators to manage the cloud.

After logging in, the dashboard opens on the project overview, which shows the project's resource usage against its
quotas:

![Horizon project overview](images/horizon-overview.png)

## Navigation

Almost everything that can be done with the command-line client can also be done in Horizon. The menu is organized as
follows (the exact entries depend on which services are enabled):

| Section | Area | Pages |
| --- | --- | --- |
| **Project** | | API Access |
| | Compute | Overview, Instances, Images, Key Pairs, Server Groups |
| | Volumes | Volumes, Snapshots, Groups, Group Snapshots |
| | Network | Network Topology, Networks, Routers, Security Groups, Floating IPs |
| | Object Store | Containers |
| | Orchestration | Stacks, Resource Types, Template Versions (with the Heat dashboard plugin) |
| **Admin** | | Overview |
| | Compute | Hypervisors, Host Aggregates, Instances, Flavors, Images |
| | Volumes | Volumes, Snapshots, Volume Types, Groups, Group Snapshots, Group Types |
| | Network | Networks, Routers, Floating IPs, RBAC Policies |
| | System | Defaults, Metadata Definitions, System Information |
| **Identity** | | Domains, Projects, Users, Groups, Roles, Application Credentials |

The **Project** section manages resources within the current project, **Admin** manages the whole cloud and is only
visible to administrators, and **Identity** manages projects, users and access.

User settings, the password change page and the **OpenStack RC File** download are in the user menu, at the top right
of the page.

The **Network Topology** page is particularly useful for understanding how networks, routers and instances are
connected:

![Network topology](images/neutron-network-topology.png)

Next: [Keystone](05-keystone.md)
