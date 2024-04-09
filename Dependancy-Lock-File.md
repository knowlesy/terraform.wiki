A Terraform configuration may refer to two different kinds of external dependency that come from outside of its own codebase:

* [Providers](https://developer.hashicorp.com/terraform/language/providers/requirements), which are plugins for Terraform that extend it with support for interacting with various external systems.
* [Modules](https://developer.hashicorp.com/terraform/language/modules), which allow splitting out groups of Terraform configuration constructs (written in the Terraform language) into reusable abstractions.

Both of these dependency types can be published and updated independently from Terraform itself and from the configurations that depend on them. For that reason, Terraform must determine which versions of those dependencies are potentially compatible with the current configuration and which versions are currently selected for use.

[Version constraints](https://developer.hashicorp.com/terraform/language/expressions/version-constraints) within the configuration itself determine which versions of dependencies are potentially compatible, but after selecting a specific version of each dependency Terraform remembers the decisions it made in a dependency lock file so that it can (by default) make the same decisions again in future.

At present, the dependency lock file tracks only provider dependencies. Terraform does not remember version selections for remote modules, and so Terraform will always select the newest available module version that meets the specified version constraints. You can use an exact version constraint to ensure that Terraform will always sele

[Source](https://developer.hashicorp.com/terraform/language/files/dependency-lock)

The lock file is always named .terraform.lock.hcl, and this name is intended to signify that it is a lock file for various items that Terraform caches in the .terraform subdirectory of your working directory.

Terraform automatically creates or updates the dependency lock file each time you run [the terraform init command](https://developer.hashicorp.com/terraform/cli/commands/init).

If a particular provider has no existing recorded selection, Terraform will select the newest available version that matches the given version constraint, and then update the lock file to include that selection.

If a particular provider already has a selection recorded in the lock file, Terraform will always re-select that version for installation, even if a newer version has become available. You can override that behavior by adding the -upgrade option when you run terraform init