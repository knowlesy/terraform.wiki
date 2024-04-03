"You can use provisioners to model specific actions on the local machine or on a remote machine in order to prepare servers or other infrastructure objects for service." [Source](https://developer.hashicorp.com/terraform/language/resources/provisioners/syntax)

EXAMPLE

```
  provisioner "remote-exec" {
    inline = [
      "sudo apt-get update && sudo apt-get upgrade -y"
    ]
```

[Code](https://github.com/knowlesy/terraform/blob/main/Misc/Provisioners/main.tf)

_Note: Chef, Habitat, Puppet, and Salt Masterless provisioners were removed in Terraform v0.15.0._

Current provisioners 
* [file](https://developer.hashicorp.com/terraform/language/resources/provisioners/file)
* [local-exec](https://developer.hashicorp.com/terraform/language/resources/provisioners/local-exec)
* [remote-exec](https://developer.hashicorp.com/terraform/language/resources/provisioners/remote-exec)


### remote-exec

The `remote-exec` provisioner invokes a script on a remote resource after it is created. This can be used to run a configuration management tool, bootstrap into a cluster, etc. To invoke a local process, see the local-exec [provisioner](https://developer.hashicorp.com/terraform/language/resources/provisioners/local-exec) instead. The `remote-exec` provisioner requires a [connection](https://developer.hashicorp.com/terraform/language/resources/provisioners/connection) and supports both _ssh and winrm_.


### local-exec

The _local-exec_ provisioner invokes a local executable after a resource is created. This invokes a process on the machine running Terraform, not on the resource. See the remote-exec [provisioner](https://developer.hashicorp.com/terraform/language/resources/provisioners/remote-exec) to run commands on the resource.

Note that even though the resource will be fully created when the provisioner is run, there is no guarantee that it will be in an operable state - for example system services such as sshd may not be started yet on compute resources.

### file

The `file `provisioner copies files or directories from the machine running Terraform to the newly created resource. The file provisioner supports both _ssh and winrm_ type [connections](https://developer.hashicorp.com/terraform/language/resources/provisioners/connection).

### Creation / Destroy Time Provisioners

"By default, provisioners run when the resource they are defined within is created. Creation-time provisioners are only run during creation, not during updating or any other lifecycle. They are meant as a means to perform bootstrapping of a system."  [source](https://developer.hashicorp.com/terraform/language/resources/provisioners/syntax#creation-time-provisioners)

"If `when = destroy` is specified, the provisioner will run when the resource it is defined within is destroyed." [source](https://developer.hashicorp.com/terraform/language/resources/provisioners/syntax#destroy-time-provisioners)

Example 

```
 provisioner "local-exec" {
    when    = destroy
    command = "echo 'Destroy-time provisioner'"
  }
```

### handling failure
By default, provisioners that fail will also cause the Terraform apply itself to fail. The on_failure setting can be used to change this. The allowed values are:

* [continue](https://developer.hashicorp.com/terraform/language/resources/provisioners/syntax#continue) - Ignore the error and continue with creation or destruction.

* [fail](https://developer.hashicorp.com/terraform/language/resources/provisioners/syntax#fail) - Raise an error and stop applying (the default behavior). If this is a creation provisioner, taint the resource.

[source](https://developer.hashicorp.com/terraform/language/resources/provisioners/syntax#failure-behavior)
