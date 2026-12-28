# Packstack

> [!WARNING]
> Legacy content from 2019 (OpenStack Rocky, CentOS 7), kept for historical reference. Versions, commands and package repositories may no longer work. For current material, see the [main guide](../../README.md).

**All-in-one OpenStack installation on CentOS 7 using [Packstack](https://github.com/nu11secur1ty/Install-Cloud-Platform-with-OpenStack-in-RHEL-CentOS-7/blob/master/install_Openstack.md).**

Every occurrence of `CHANGE_ME` in `install.sh` must be replaced with a password of your choice before running the script.

## Before you begin

Before running the installation, check the following:

- Adjust the settings in `install.sh` to match your machine.
- Replace every `CHANGE_ME` placeholder with your own password.

## Installation

Run the script on the target machine:

```bash
sh install.sh
```

When the installation finishes, open `https://<IP>/dashboard` in a web browser, for example:

```text
https://192.168.1.40/dashboard
```

## Notes

1. If an error occurs, run the following script:

   ```bash
   sh error.sh
   ```

2. If you still cannot reach the OpenStack web dashboard on port 443, change the answer file path in the line below in `install.sh` and restart the installation:

   ```bash
   packstack --answer-file /root/13.04.16.conf
   ```

> **Note:** `install.sh` is kept exactly as it was originally written and contains known defects. The line `sed -i 's/PermitRootLogin yes #/' /etc/ssh/sshd_config` is an incomplete `sed` substitution and fails with an "unterminated `s' command" error, and `yum remove –y` uses an en dash (`–`) instead of a hyphen, so `–y` is treated as a package name rather than the `-y` option. Review the script before running it.

![OpenStack dashboard](OpenStack.png)
