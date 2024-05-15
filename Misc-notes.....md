### CLI Configuration File (.terraformrc or terraform.rc)
The CLI configuration file configures per-user settings for CLI behaviors, which apply across all Terraform working directories. This is separate from [your infrastructure configuration](https://developer.hashicorp.com/terraform/language).

Locations
The configuration can be placed in a single file whose location depends on the host operating system:

* On Windows, the file must be named terraform.rc and placed in the relevant user's %APPDATA% directory. The physical location of this directory depends on your Windows version and system configuration; use $env:APPDATA in PowerShell to find its location on your system.
* On all other systems, the file must be named .terraformrc (note the leading period) and placed directly in the home directory of the relevant user.

### providers schema

The `terraform providers schema` command is used to print detailed schemas for the providers used in the current configuration.

### tf cloud

The `terraform logout` command is used to remove credentials stored by terraform login

### Supported Operating Systems
Terraform Enterprise currently supports running under the following operating systems:

* Debian 10 / 11
* Ubuntu 18.04 / 20.04
* Red Hat Enterprise Linux 7.4 - 7.9 / 8.4 - 8.7 ([RedHat Linux Requirements](https://developer.hashicorp.com/terraform/enterprise/replicated/requirements/os-specific/rhel-requirements))
* CentOS 7.4 - 7.9 / 8.4 ([CentOS Requirements](https://developer.hashicorp.com/terraform/enterprise/replicated/requirements/os-specific/centos-requirements))
* Amazon Linux 2.0
* Oracle Linux 7.4 - 7.9 / 8.4

### formatting

Indent two spaces for each nesting level

### backend

With a partial configuration, the remaining configuration arguments must be provided as part of [the initialization process](https://developer.hashicorp.com/terraform/cli/init).

There are several ways to supply the remaining arguments:

* File: A configuration file may be specified via the init command line. To specify a file, use the -backend-config=PATH option when running terraform init. If the file contains secrets it may be kept in a secure data store, such as [Vault](https://www.vaultproject.io/), in which case it must be downloaded to the local disk before running Terraform.

* Command-line key/value pairs: Key/value pairs can be specified via the init command line. Note that many shells retain command-line flags in a history file, so this isn't recommended for secrets. To specify a single key/value pair, use the -backend-config="KEY=VALUE" option when running terraform init.

* Interactively: Terraform will interactively ask you for the required values, unless interactive input is disabled. Terraform will not prompt for optional values.

