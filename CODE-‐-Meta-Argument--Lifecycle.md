The [Resource Behavior](https://developer.hashicorp.com/terraform/language/resources/behavior) page describes the general lifecycle for resources. Some details of that behavior can be customized using the special nested `lifecycle `block within a resource block body.

[Source](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle)

* create_before_destroy - newer item is created before the destroy 
* prevent_destroy - stops item being destroyed 
* ignore_changes - ignores any modifications 
* replace_traggered_by - replaces the resource when any of the referenced items change.


