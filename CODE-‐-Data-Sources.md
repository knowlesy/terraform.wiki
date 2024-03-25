"Data sources allow Terraform to use information defined outside of Terraform, defined by another separate Terraform configuration, or modified by functions." [Source](https://developer.hashicorp.com/terraform/language/data-sources)


Example
![image](https://github.com/knowlesy/terraform/assets/20459678/33ac4a3b-bf3e-47a6-8db6-4f10648db7e1)


Terraform reads data resources during the planning phase when possible, but announces in the plan when it must defer reading resources until the apply phase to preserve the order of operations. Terraform defers reading data resources in the following situations:

At least one of the given arguments is a managed resource attribute or other value that Terraform cannot predict until the apply step.
The data resource depends directly on a managed resource that itself has planned changes in the current plan.
The data resource has [custom conditions](https://developer.hashicorp.com/terraform/language/data-sources#custom-condition-checks) and it depends directly or indirectly on a managed resource that itself has planned changes in the current plan.