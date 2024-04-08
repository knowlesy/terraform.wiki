NOTE : There are 2 methods of import cli and code block. this will focus on the block, see the commands page for accomplishing this via the cli.


"Use the import block to import existing infrastructure resources into Terraform, bringing them under Terraform's management. Unlike the terraform import command, configuration-driven import using import blocks is predictable, works with CICD pipelines, and lets you preview an import operation before modifying state." [source](https://developer.hashicorp.com/terraform/language/import)

Once imported, Terraform tracks the resource in your state file. You can then manage the imported resource like any other, updating its attributes and destroying it as part of a standard resource lifecycle.

Example code 

```
import {
  to = aws_instance.example
  id = "i-abcd1234"
}

resource "aws_instance" "example" {
  name = "hashi"
  # (other resource arguments...)
}


NOTE: If you do not set the `provider `argument, Terraform attempts to import from the default provider.

```

Documentation on generating [configuration](https://developer.hashicorp.com/terraform/language/import/generating-configuration)

If any resources targeted by an `import `block do not exist in your configuration, Terraform then generates and writes configuration for those resources in generated_resources.tf.

Example
```
terraform plan -generate-config-out=generated_resources.tf
```
To generate configuration, run terraform plan with the -generate-config-out flag and supply a new file path. Do not supply a path to an existing file, or Terraform throws an error.


