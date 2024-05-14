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