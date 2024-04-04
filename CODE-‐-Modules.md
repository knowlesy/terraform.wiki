"Modules are containers for multiple resources that are used together. A module consists of a collection of _.tf and/or .tf.json_ files kept together in a directory.

Modules are the main way to package and reuse resource configurations with Terraform."

[source](https://developer.hashicorp.com/terraform/language/modules)

**[Available Modules](https://registry.terraform.io/browse/modules)** - These will be a micture of community and enterprise modules available for you to intergrate witnin your terraform code 

[Example Module](https://github.com/knowlesy/terraform/blob/main/Misc/mod_demo/moduledemo.tf) - Basic module example and another [example](https://github.com/knowlesy/terraform/tree/main/Misc/mod_demo_2) using variables and finally a third example using locals [here](https://github.com/knowlesy/terraform/tree/main/Misc/mod_demo_3).


[Using Modules](https://developer.hashicorp.com/terraform/language/modules#using-modules)

* [Module Blocks](https://developer.hashicorp.com/terraform/language/modules/syntax) documents the syntax for calling a child module from a parent module, including meta-arguments like for_each.

* [Module Sources](https://developer.hashicorp.com/terraform/language/modules/sources) documents what kinds of paths, addresses, and URIs can be used in the source argument of a module block.

The Meta-Arguments section documents special arguments that can be used with every module, including [`providers`](https://developer.hashicorp.com/terraform/language/meta-arguments/module-providers), [`depends_on`](https://developer.hashicorp.com/terraform/language/meta-arguments/depends_on), [`count`](https://developer.hashicorp.com/terraform/language/meta-arguments/count), and [`for_each`](https://developer.hashicorp.com/terraform/language/meta-arguments/for_each).