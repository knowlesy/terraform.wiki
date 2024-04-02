## How TF works
* It Creates a object that exists in a confiuration but not linked to any object that is in the state
* It wil DESTROY any resource that exists in the sate but not in the config.
* It will update an object/resouyrce in place when its arguments have changed (think VM size / type) 
* It will recreate (destroy and create) when there are API limitations 


## Limitations 

How to go against the default behaviour - for example someone expands a disk manually outside fo terraform 

Example

```
resource "azurerm_data_disk" "example" {
  # ...

  lifecycle {
    ignore_changes = [size]
  }
}
```


## Meta-Argument - Lifecycle

The [Resource Behavior](https://developer.hashicorp.com/terraform/language/resources/behavior) page describes the general lifecycle for resources. Some details of that behavior can be customized using the special nested `lifecycle `block within a resource block body.

[Source](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle)

* create_before_destroy - newer item is created before the destroy 
* prevent_destroy - stops item being destroyed 
* ignore_changes - ignores any modifications 
* replace_traggered_by - replaces the resource when any of the referenced items change.


List of other meta arguments

* [depends_on](https://developer.hashicorp.com/terraform/language/meta-arguments/depends_on) ensure an object isnt created in advance of another in which it may depend.
* [count](https://developer.hashicorp.com/terraform/language/meta-arguments/count) Terraform will create that many instances
* [for_each](https://developer.hashicorp.com/terraform/language/meta-arguments/for_each) enables managung of several objectes without writing repeated code 
* [provider](https://developer.hashicorp.com/terraform/language/meta-arguments/resource-provider) states which provider for the resource
* [lifecycle](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle)