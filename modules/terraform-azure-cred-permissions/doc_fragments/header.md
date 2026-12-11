# Terraform Module for Cloudera on Azure Credential Prerequisites

This module contains resource files and example variable definition files for creation of Cross Account Credential pre-requisite for Cloudera on Azure. This includes creation of a Azure Entra ID application, a client secret and a Service Principal with appropriate Role Assignments.

Support for using a pre-existing Entra Application is provided via the `existing_xaccount_app_client_id` input variable. When this is set resources are created. Instead a lookup of the details of the existing Entra ID application takes place and is returned.

## Usage

The [examples](./examples) directory has examples of Azure Resource Group creation:

* `ex01-minimal-inputs` uses the minimum set of inputs to create a Azure Entra ID Application suitable for Cloudera on Azure credential.

* `ex02-existing-app` passes a pre-existing Cross Account Application to the module. In this case no resources are created.

In each directory an example `terraform.tfvars.sample` values file is included to show input variable values.

## Application password expiry and rotation

By default, the module omits the password expiry date. Microsoft Graph currently
[defaults to two years from the start date](https://learn.microsoft.com/en-us/graph/api/application-addpassword?view=graph-rest-1.0#request-body);
this is not exactly the same as 730 days around leap years. The password does not
rotate automatically unless `xaccount_app_password_rotation_days` is set.
These settings do not manage the password of an existing application supplied
through `existing_xaccount_app_client_id`.

Set `xaccount_app_password_end_date` to an RFC3339 timestamp to specify an
absolute expiry instead. This date remains fixed across rotations; update it
before it expires, including before replacing a password. Both expiry changes
and rotation can replace the existing password.

Scheduled replacement is opt-in via a positive whole number of days in
`xaccount_app_password_rotation_days`. Terraform must be run regularly: rotation
only occurs on a Terraform run after the interval has elapsed. The timer starts
when the time resource is created, not necessarily when an existing password was
created. Choose an interval that allows for missed runs and remediation before
the *actual* expiry; enabling a timer does not extend an existing password's life.
Monitor the actual expiry and alert in advance in both manual and scheduled modes.

**Scheduled replacement is not a staged, zero-downtime rotation.** The module
manages one password and may delete it before all consumers have adopted the
replacement. Before enabling unattended rotation, verify how the Cloudera
credential and any other consumers are updated and test the complete handover
and recovery procedure. For a controlled handover, create a second password,
update all consumers, verify authentication, and only then retire the old
password. This requires a separate staged process; it is not implemented by the
single-password resource here. Secure Terraform state and secret distribution.

## Migration from relative expiry

`xaccount_app_password_end_date_relative` is no longer supported. Remove it
from module calls, including calls that explicitly set the old `17520h` default.
Passing a non-null value now produces a validation error. Use
`xaccount_app_password_end_date` if an explicit expiry is required, or omit it
to use the Azure default. An absolute date is not a recurring duration, so
callers requiring a custom lifetime on every rotation must manage that date.

Check the current password's actual expiry in Entra ID; do not assume the old
duration was honored by every provider version. Review the Terraform plan before
applying: removing the old argument, setting a new expiry, or enabling rotation
may cause password replacement. If replacement is planned, coordinate a safe
handover with Cloudera and all other consumers before applying.
