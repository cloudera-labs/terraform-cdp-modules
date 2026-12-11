# Terraform Module for Cloudera Prerequisites on Azure

This module contains resource files and example variable definition files for creating the prerequisite Azure cloud resources required for Cloudera on Azure.

## Usage

The [examples](./examples) directory has example Azure Cloud Service Provider deployments for different scenarios:

* `ex01-minimal-inputs` uses the minimum set of inputs for the module.

* `ex02-existing-rg` uses a pre-existing Azure resource group.

In each directory an example `terraform.tfvars.sample` values file is included to show input variable values.

For cross-account application password expiry, optional scheduled rotation,
and migration guidance, see the [Azure credential prerequisites module](../terraform-azure-cred-permissions/README.md#application-password-expiry-and-rotation).
