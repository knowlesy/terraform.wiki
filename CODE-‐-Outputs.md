"Output values make information about your infrastructure available on the command line, and can expose information for other Terraform configurations to use. Output values are similar to return values in programming languages." [source](https://developer.hashicorp.com/terraform/language/values/outputs)

![image](https://github.com/knowlesy/terraform/assets/20459678/0db82557-b982-404d-a455-a7acf6ecc01d)


Example of it in use 

```
output "not_secure_sas_url_query_string" {
  value = data.azurerm_storage_account_blob_container_sas.example.sas
}
```


[Example](https://github.com/knowlesy/terraform/blob/main/Misc/Outputs/sensitive_info/main.tf) - of using outputs and dealing with sensitive outputs 

REMINDER: the output when marked as sensitibve will not be removed or obfuscated in the state 