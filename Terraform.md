# Table of Contents
* [Operations](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Terraform#operations)
* [Recipes](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Terraform#recipes)
* [Troubleshooting](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Terraform#troubleshooting)

# Operations
* `terraform apply`: execute a cached plan.
* `terraform destroy`: delete and tear down Terraform-managed infrastructure.
* `terraform init`: initialize a directory by pulling down all relevant providers.
* `terraform plan`: build a cache of instructions `apply`|`destroy`.
  * _Options_
  * `-destroy`: show planned destruction
* `terraform refresh`: reconcile the known state versus the real-world infrastructure.

# Recipes
* __Load module from a Git, GitLab, or other non-GitHub repository__

```
module "boxmodule" {
    source = "git::ssh://git@gitserver.churchoffoxx.net/path/to/terraform-boxmodule"
    [...]
}
```

# Troubleshooting
* __Problem:__ fails to apply with a message, "The attempted operation cannot be performed in the current state (Powered on)."
* __Solution:__ try the operation again, the provider may have been busy during the time of running.
