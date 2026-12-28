# Heat (Orchestration)

> [!NOTE]
> This page is a work in progress.

Heat is the OpenStack Orchestration service. It deploys and manages complete application stacks from templates
written in YAML (HOT, the Heat Orchestration Template format). A single template can describe most resource types,
such as instances, floating IPs, volumes, security groups and users, as well as more advanced features such as
high-availability instances, autoscaling and nested stacks.

Templates are managed as **stacks**: creating a stack provisions every resource in the template, and deleting it
removes them all.

Heat is enabled in this guide through the `heat` and `heat-dashboard` plugins in `local.conf` (see
[Installation](02-installation.md)). In Horizon, stacks are under Project > Orchestration > Stacks.

To learn more, see the [Heat documentation](https://docs.openstack.org/heat/latest/) and the
[template guide](https://docs.openstack.org/heat/latest/template_guide/index.html).
