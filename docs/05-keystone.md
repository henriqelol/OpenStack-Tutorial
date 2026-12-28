# Keystone (Identity)

Keystone is the OpenStack Identity service. It provides:

- **Identity**: validation of credentials and data about users and groups.
- **Resources**: data about domains and projects.
- **Assignment**: roles, and which roles each user or group has on each project.
- **Token**: issues and validates the tokens used to authenticate requests once a user's credentials have been
  verified.
- **Catalog**: the list of available services and their endpoints.

Creating projects, users, groups and roles requires the `admin` role. To list the roles assigned to your user:

```bash
openstack role assignment list --user admin --names
```

## Configuring the command-line client

The first time you run a command such as `openstack service list`, you will get the error
`Missing value auth-url required for auth plugin password`. The client needs a set of environment variables that tell
it how to reach Keystone and which credentials to use.

To set them, download the **OpenStack RC File** from the user menu at the top right of Horizon, save it as
`admin-openrc.sh` and load it into your shell:

```bash
source admin-openrc.sh
```

You will be prompted for the password of the `admin` user. The file looks similar to the following:

<details>
<summary>admin-openrc.sh</summary>

```bash
#!/usr/bin/env bash
export OS_AUTH_URL=http://<HOST_IP>/identity
export OS_PROJECT_ID=<PROJECT_ID>
export OS_PROJECT_NAME="admin"
export OS_USER_DOMAIN_NAME="Default"
export OS_PROJECT_DOMAIN_ID="default"
unset OS_TENANT_ID
unset OS_TENANT_NAME
export OS_USERNAME="admin"
echo "Please enter your OpenStack Password for project $OS_PROJECT_NAME as user $OS_USERNAME: "
read -sr OS_PASSWORD_INPUT
export OS_PASSWORD=$OS_PASSWORD_INPUT
export OS_REGION_NAME="RegionOne"
export OS_INTERFACE=public
export OS_IDENTITY_API_VERSION=3
```

</details>

On DevStack you can also load the credentials directly from the DevStack directory:

```bash
source ~/devstack/openrc admin admin
```

Check that the variables are set with `env | grep OS_`, then run `openstack service list` again:

![Output of openstack service list](images/keystone-service-list.png)

> [!TIP]
> `openstack --help` lists every available command, and `--help` after any command shows its options, for example
> `openstack user create --help`.

## Projects

**Dashboard:** Identity > Projects > Create Project.

**CLI:**

```bash
openstack project create my-project
openstack project list
```

## Users

**Dashboard:** Identity > Users > Create User.

**CLI:** create the user with a default project, an email address and a password (you will be prompted for it):

```bash
openstack user create --project my-project --email user@example.com --password-prompt my-user
openstack user list
openstack user show my-user
```

A user can only log in and use a project after receiving a role on it. The following command grants the `member` role
on `my-project`; use `admin` only for users who must administer the cloud:

```bash
openstack role add --user my-user --project my-project member
```

The user can now log in to Horizon with their username and password.

## Groups

Groups make it easier to manage access for several users at once: roles assigned to a group apply to all its members.

**Dashboard:** Identity > Groups > Create Group.

**CLI:**

```bash
openstack group create my-group
openstack group add user my-group my-user
openstack group contains user my-group my-user
openstack role add --group my-group --project my-project member
```

## Roles

OpenStack ships with the `admin`, `member` and `reader` roles. Custom roles can be created for use in service policies.

**Dashboard:** Identity > Roles > Create Role.

**CLI:**

```bash
openstack role create my-role
openstack role list
```

Next: [Glance](06-glance.md)
