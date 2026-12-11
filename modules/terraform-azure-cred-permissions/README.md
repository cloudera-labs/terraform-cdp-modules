<!-- BEGIN_TF_DOCS -->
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

## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.9.0 |
| <a name="requirement_azuread"></a> [azuread](#requirement\_azuread) | >= 2.46.0, < 4.0.0 |
| <a name="requirement_azurerm"></a> [azurerm](#requirement\_azurerm) | >= 4.0.0 |
| <a name="requirement_time"></a> [time](#requirement\_time) | >= 0.9.1, < 1.0.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_azuread"></a> [azuread](#provider\_azuread) | >= 2.46.0, < 4.0.0 |
| <a name="provider_azurerm"></a> [azurerm](#provider\_azurerm) | >= 4.0.0 |
| <a name="provider_time"></a> [time](#provider\_time) | >= 0.9.1, < 1.0.0 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [azuread_application.cdp_xaccount_app](https://registry.terraform.io/providers/hashicorp/azuread/latest/docs/resources/application) | resource |
| [azuread_application_password.cdp_xaccount_app_password](https://registry.terraform.io/providers/hashicorp/azuread/latest/docs/resources/application_password) | resource |
| [azuread_service_principal.cdp_xaccount_app_sp](https://registry.terraform.io/providers/hashicorp/azuread/latest/docs/resources/service_principal) | resource |
| [azurerm_role_assignment.cdp_xaccount_role](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [time_rotating.xaccount_password](https://registry.terraform.io/providers/hashicorp/time/latest/docs/resources/rotating) | resource |
| [azuread_application.existing_xaccount_app](https://registry.terraform.io/providers/hashicorp/azuread/latest/docs/data-sources/application) | data source |
| [azuread_client_config.current](https://registry.terraform.io/providers/hashicorp/azuread/latest/docs/data-sources/client_config) | data source |
| [azurerm_subscription.sub_details](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/data-sources/subscription) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_azure_subscription_id"></a> [azure\_subscription\_id](#input\_azure\_subscription\_id) | Azure Subscription ID | `string` | `null` | no |
| <a name="input_existing_xaccount_app_client_id"></a> [existing\_xaccount\_app\_client\_id](#input\_existing\_xaccount\_app\_client\_id) | Client ID of existing Azure AD Application for Cloudera Cross Account. If set then no application or SPN resources are created. | `string` | `null` | no |
| <a name="input_existing_xaccount_app_pword"></a> [existing\_xaccount\_app\_pword](#input\_existing\_xaccount\_app\_pword) | Password of existing Azure AD Application for Cloudera Cross Account. If set then no application or SPN resources are created. | `string` | `null` | no |
| <a name="input_skip_xaccount_app_data_source"></a> [skip\_xaccount\_app\_data\_source](#input\_skip\_xaccount\_app\_data\_source) | Skip reading Azure AD application details via data source. <br/>Set to true when the Terraform executor lacks Azure Entra ID read permissions.<br/>and all required app details are provided explicitly via variables.<br/>When true and using an existing app, you must provide existing\_xaccount\_app\_client\_id and existing\_xaccount\_app\_pword. | `bool` | `false` | no |
| <a name="input_xaccount_app_name"></a> [xaccount\_app\_name](#input\_xaccount\_app\_name) | Cross account application name within Azure Active Directory | `string` | `null` | no |
| <a name="input_xaccount_app_owners"></a> [xaccount\_app\_owners](#input\_xaccount\_app\_owners) | List principals object IDs that will be granted ownership of the Cross Account application. If not specified the executing principal will be set as the owner. | `list(string)` | `null` | no |
| <a name="input_xaccount_app_password_end_date"></a> [xaccount\_app\_password\_end\_date](#input\_xaccount\_app\_password\_end\_date) | Absolute RFC3339 expiry for the generated application password, or null to use the Azure default. | `string` | `null` | no |
| <a name="input_xaccount_app_password_end_date_relative"></a> [xaccount\_app\_password\_end\_date\_relative](#input\_xaccount\_app\_password\_end\_date\_relative) | Deprecated. Must be null; use xaccount\_app\_password\_end\_date or omit it to use the Azure default. | `string` | `null` | no |
| <a name="input_xaccount_app_password_rotation_days"></a> [xaccount\_app\_password\_rotation\_days](#input\_xaccount\_app\_password\_rotation\_days) | Interval in whole days for scheduled application password replacement, or null to disable it. | `number` | `null` | no |
| <a name="input_xaccount_app_role_assignments"></a> [xaccount\_app\_role\_assignments](#input\_xaccount\_app\_role\_assignments) | List of Role Assignments for the Cross Account Service Principal. If scope is not specified then scope is set to var.azure\_subscription\_id | <pre>list(object({<br/>    role        = string<br/>    description = string<br/>    scope       = optional(string)<br/>    })<br/>  )</pre> | <pre>[<br/>  {<br/>    "description": "Contributor Role to Cross Account Service Principal at Subscription Level",<br/>    "role": "Contributor"<br/>  }<br/>]</pre> | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_azure_xaccount_app"></a> [azure\_xaccount\_app](#output\_azure\_xaccount\_app) | Full details for the Azure AD Cross Account Application |
| <a name="output_azure_xaccount_app_client_id"></a> [azure\_xaccount\_app\_client\_id](#output\_azure\_xaccount\_app\_client\_id) | Client ID for the Azure AD Cross Account Application |
| <a name="output_azure_xaccount_app_pword"></a> [azure\_xaccount\_app\_pword](#output\_azure\_xaccount\_app\_pword) | Password for the Azure AD Cross Account Application |
| <a name="output_azure_xaccount_service_principal_id"></a> [azure\_xaccount\_service\_principal\_id](#output\_azure\_xaccount\_service\_principal\_id) | ID for the Azure AD Cross Account Service Principal |
<!-- END_TF_DOCS -->