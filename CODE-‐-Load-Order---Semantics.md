"Terraform normally loads all of the .tf and .tf.json files within a directory and expects each one to define a distinct set of configuration objects. If two files attempt to define the same object, Terraform returns an error.

In some rare cases, it is convenient to be able to override specific portions of an existing configuration object in a separate file."

[Source](https://developer.hashicorp.com/terraform/language/files/override)

Good practise is to break down .tf files into what their responsible for example 

* variables.tf
* vm.tf
* permissions.tf
* provisioner.tf
