"Modules are containers for multiple resources that are used together. A module consists of a collection of _.tf and/or .tf.json_ files kept together in a directory.

Modules are the main way to package and reuse resource configurations with Terraform."

[source](https://developer.hashicorp.com/terraform/language/modules)

**[Available Modules](https://registry.terraform.io/browse/modules)** - These will be a micture of community and enterprise modules available for you to intergrate witnin your terraform code 

[Example Module](https://github.com/knowlesy/terraform/blob/main/Misc/mod_demo/moduledemo.tf) - Basic module example and another [example](https://github.com/knowlesy/terraform/tree/main/Misc/mod_demo_2) using variables and finally a third example using locals [here](https://github.com/knowlesy/terraform/tree/main/Misc/mod_demo_3).


[Using Modules](https://developer.hashicorp.com/terraform/language/modules#using-modules)

* [Module Blocks](https://developer.hashicorp.com/terraform/language/modules/syntax) documents the syntax for calling a child module from a parent module, including meta-arguments like for_each.

* [Module Sources](https://developer.hashicorp.com/terraform/language/modules/sources) documents what kinds of paths, addresses, and URIs can be used in the source argument of a module block.

The Meta-Arguments section documents special arguments that can be used with every module, including [`providers`](https://developer.hashicorp.com/terraform/language/meta-arguments/module-providers), [`depends_on`](https://developer.hashicorp.com/terraform/language/meta-arguments/depends_on), [`count`](https://developer.hashicorp.com/terraform/language/meta-arguments/count), and [`for_each`](https://developer.hashicorp.com/terraform/language/meta-arguments/for_each).


[Using registry modules](https://developer.hashicorp.com/terraform/tutorials/modules/module-use) here is an [example](https://github.com/knowlesy/terraform/tree/main/Misc/mod_demo_4) of calling a registry module 

Publishing your own module you can read about the requirements [here](https://developer.hashicorp.com/terraform/registry/modules/publish#publishing-a-public-module). 

Part of the module requirements is understanding the [module structure](https://developer.hashicorp.com/terraform/language/modules/develop/structure )

```
.
├── README.md
├── main.tf
├── variables.tf
├── outputs.tf
├── ...
├── modules/
│   ├── nestedA/
│   │   ├── README.md
│   │   ├── variables.tf
│   │   ├── main.tf
│   │   ├── outputs.tf
│   ├── nestedB/
│   ├── .../
├── examples/
│   ├── exampleA/
│   │   ├── main.tf
│   ├── exampleB/
│   ├── .../
```

Some other requirements

* Must be on github
* Must be 3 part name terraform-<PROVIDER>-<NAME>
* repo description will populate module description
* follow the standard structure as per above
* use semantic versioning