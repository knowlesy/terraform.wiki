A local value assigns a name to an [expression](https://developer.hashicorp.com/terraform/language/expressions), so you can use the name multiple times within a module instead of repeating the expression. ([source](https://developer.hashicorp.com/terraform/language/values/locals))

locals are not limited to literal constants; they can also reference other values in the module in order to transform or combine them, including variables, resource attributes, or other local value. Finally conditional expressions are also possible. 

![image](https://github.com/knowlesy/terraform/assets/20459678/b1069693-5e06-4314-bee4-b28c52ade8bd)


See the example below 

![image](https://github.com/knowlesy/terraform/assets/20459678/674ffa14-4880-4dd4-a866-199c220d322c)

Code example [here](https://github.com/knowlesy/terraform/tree/main/Misc/locals)

Note try and use these sparingly as it can complicate troubleshooting 