"Terraform has detailed logs that you can enable by setting the TF_LOG environment variable to any value. Enabling this setting causes detailed logs to appear on stderr.

You can set TF_LOG to one of the log levels (in order of decreasing verbosity) TRACE, DEBUG, INFO, WARN or ERROR to change the verbosity of the logs." [source](https://developer.hashicorp.com/terraform/internals/debugging)

Enabling 

[Linux/Mac](https://support.hashicorp.com/hc/en-us/articles/360001113727-Enabling-trace-level-logs-in-Terraform-CLI-Cloud-or-Enterprise#:~:text=Terraform%20Enterprise%20UI.-,Unix/Linux%20%26%20macOS,-In%20your%20Linux)

[Windows](https://support.hashicorp.com/hc/en-us/articles/360001113727-Enabling-trace-level-logs-in-Terraform-CLI-Cloud-or-Enterprise#:~:text=running%3A%20unset%20TF_LOG-,Windows,-In%20your%20PowerShell)

`TF_LOG_PATH ` is a variable to specify a specific detination for the log

Dont forget to inspect the state as this should be the source of truth however tht isnt always the case 

Using the console can also help, see https://prefetch.net/blog/2020/04/27/using-the-terraform-console-to-debug-interpolation-syntax/ 