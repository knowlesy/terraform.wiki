"Within top-level block constructs like resources, expressions can usually be used only when assigning a value to an argument using the name = expression form. This covers many uses, but some resource types include repeatable nested blocks in their arguments" [source](https://developer.hashicorp.com/terraform/language/expressions/dynamic-blocks)


```
resrouce "firewall rule" "fw1"{
...stuff
}"

resrouce "firewall rule" "fw2"{
...stuff
}"

resrouce "firewall rule" "fw3"{
...stuff
}"
```

Could become the below - "which is supported inside resource, data, provider, and provisioner"

```
variabe "rules" {
default = [80, 443, 25]
}

resrouce "firewall rule" "fw"{

dynamic "ports" {
for_each = var.rules
content {
inbound = ingress.value
outbound = ingress.value
protocol = tcp
address = ["1.1.1.1"]
    }
  }
}
```

Code Example
![image](https://github.com/knowlesy/terraform/assets/20459678/ef2d8981-a1df-4195-a61d-ee6bb320d4ba)

[Source](https://github.com/knowlesy/terraform/blob/main/Misc/dynamic%20blocks/main.tf)