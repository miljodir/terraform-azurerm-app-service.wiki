<!--
Replace this comment with an introduction about the module!
Text and markdown up here will be preserved over time,
while the rest of the wiki page is generated from the release process.
-->

<!-- WARNING: Sections below this comment will be replaced and/or added to automatically. -->

<!-- BEGIN DOCS -->
# Module Location
To use this module in your Terraform, use the below source value.

```hcl
module "main" {
  source = "git@github.com:miljodir/terraform-azurerm-app-service?ref=1.8.0"

  # also any inputs for the module (see below)
}
```

# Module Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.5 |
| <a name="requirement_azurecaf"></a> [azurecaf](#requirement\_azurecaf) | ~> 1.2, >= 1.2.22 |
| <a name="requirement_azurerm"></a> [azurerm](#requirement\_azurerm) | > 4.0, < 6.0 |

## Providers

No providers.

## Modules

| Name | Source | Version |
|------|--------|---------|
| <a name="module_container_web_app"></a> [container\_web\_app](#module\_container\_web\_app) | ./modules/container-web-app | n/a |
| <a name="module_linux_web_app"></a> [linux\_web\_app](#module\_linux\_web\_app) | ./modules/linux-web-app | n/a |
| <a name="module_network_vars"></a> [network\_vars](#module\_network\_vars) | git@github.com:miljodir/cp-shared.git//modules/public_nw_ips | public_nw_ips/v1 |
| <a name="module_service_plan"></a> [service\_plan](#module\_service\_plan) | miljodir/app-service-plan/azurerm | ~> 1.0 |
| <a name="module_windows_web_app"></a> [windows\_web\_app](#module\_windows\_web\_app) | ./modules/windows-web-app | n/a |

## Resources

No resources.

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_resource_group_name"></a> [resource\_group\_name](#input\_resource\_group\_name) | Resource group name. | `string` | n/a | yes |
| <a name="input_workload"></a> [workload](#input\_workload) | Workload name. | `string` | n/a | yes |
| <a name="input_app_service_custom_name"></a> [app\_service\_custom\_name](#input\_app\_service\_custom\_name) | Name of the App Service, generated if not set. | `string` | `""` | no |
| <a name="input_app_service_environment_id"></a> [app\_service\_environment\_id](#input\_app\_service\_environment\_id) | The ID of the App Service Environment to create this Service Plan in. Requires an Isolated SKU. Use one of I1, I2, I3 for azurerm\_app\_service\_environment, or I1v2, I2v2, I3v2 for azurerm\_app\_service\_environment\_v3 | `string` | `null` | no |
| <a name="input_app_service_logs"></a> [app\_service\_logs](#input\_app\_service\_logs) | Configuration of the App Service and App Service Slot logs. [Linux](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/linux_web_app#logs) and [Windows](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/windows_web_app#logs) documentation. | <pre>object({<br>    detailed_error_messages = optional(bool)<br>    failed_request_tracing  = optional(bool)<br>    application_logs = optional(object({<br>      file_system_level = string<br>      azure_blob_storage = optional(object({<br>        level             = string<br>        retention_in_days = number<br>        sas_url           = string<br>      }))<br>    }))<br>    http_logs = optional(object({<br>      azure_blob_storage = optional(object({<br>        retention_in_days = number<br>        sas_url           = string<br>      }))<br>      file_system = optional(object({<br>        retention_in_days = number<br>        retention_in_mb   = number<br>      }))<br>    }))<br>  })</pre> | `null` | no |
| <a name="input_app_service_pe_subnet_id"></a> [app\_service\_pe\_subnet\_id](#input\_app\_service\_pe\_subnet\_id) | value of the subnet to associate the private endpoint with the Web App (Incoming traffic) | `string` | `null` | no |
| <a name="input_app_service_vnet_integration_subnet_id"></a> [app\_service\_vnet\_integration\_subnet\_id](#input\_app\_service\_vnet\_integration\_subnet\_id) | Id of the subnet to associate with the app service | `string` | `null` | no |
| <a name="input_app_settings"></a> [app\_settings](#input\_app\_settings) | Application settings for App Service. See documentation https://www.terraform.io/docs/providers/azurerm/r/app_service.html#app_settings | `map(string)` | `{}` | no |
| <a name="input_application_insights_custom_name"></a> [application\_insights\_custom\_name](#input\_application\_insights\_custom\_name) | Name of the Application Insights, generated if not set. | `string` | `""` | no |
| <a name="input_application_insights_enabled"></a> [application\_insights\_enabled](#input\_application\_insights\_enabled) | Use Application Insights for this App Service | `bool` | `true` | no |
| <a name="input_application_insights_id"></a> [application\_insights\_id](#input\_application\_insights\_id) | ID of the existing Application Insights to use instead of deploying a new one. | `string` | `null` | no |
| <a name="input_application_insights_sampling_percentage"></a> [application\_insights\_sampling\_percentage](#input\_application\_insights\_sampling\_percentage) | Specifies the percentage of sampled datas for Application Insights. Documentation [here](https://docs.microsoft.com/en-us/azure/azure-monitor/app/sampling#ingestion-sampling) | `number` | `null` | no |
| <a name="input_application_insights_type"></a> [application\_insights\_type](#input\_application\_insights\_type) | Application type for Application Insights resource | `string` | `"web"` | no |
| <a name="input_application_insights_workspace_id"></a> [application\_insights\_workspace\_id](#input\_application\_insights\_workspace\_id) | ID of the existing Log Analytics Workspace to use for storing Application Insights logs. Required if application\_insights\_enabled is true and an existing Application Insights is not used. | `string` | `null` | no |
| <a name="input_auth_settings"></a> [auth\_settings](#input\_auth\_settings) | Authentication settings. Issuer URL is generated thanks to the tenant ID. For active\_directory block, the allowed\_audiences list is filled with a value generated with the name of the App Service. See https://www.terraform.io/docs/providers/azurerm/r/app_service.html#auth_settings | `any` | `{}` | no |
| <a name="input_auth_settings_v2"></a> [auth\_settings\_v2](#input\_auth\_settings\_v2) | Authentication settings V2. See https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/linux_web_app#auth_settings_v2 | `any` | `{}` | no |
| <a name="input_authorized_ips"></a> [authorized\_ips](#input\_authorized\_ips) | IPs restriction for App Service. See documentation https://www.terraform.io/docs/providers/azurerm/r/app_service.html#ip_restriction | `list(string)` | `[]` | no |
| <a name="input_authorized_service_tags"></a> [authorized\_service\_tags](#input\_authorized\_service\_tags) | Service Tags restriction for App Service. See documentation https://www.terraform.io/docs/providers/azurerm/r/app_service.html#ip_restriction | `list(string)` | `[]` | no |
| <a name="input_authorized_subnet_ids"></a> [authorized\_subnet\_ids](#input\_authorized\_subnet\_ids) | Subnets restriction for App Service. See documentation https://www.terraform.io/docs/providers/azurerm/r/app_service.html#ip_restriction | `list(string)` | `[]` | no |
| <a name="input_backup_custom_name"></a> [backup\_custom\_name](#input\_backup\_custom\_name) | Custom name for backup | `string` | `null` | no |
| <a name="input_backup_enabled"></a> [backup\_enabled](#input\_backup\_enabled) | `true` to enable App Service backup | `bool` | `false` | no |
| <a name="input_backup_frequency_interval"></a> [backup\_frequency\_interval](#input\_backup\_frequency\_interval) | Frequency interval for the App Service backup. | `number` | `1` | no |
| <a name="input_backup_frequency_unit"></a> [backup\_frequency\_unit](#input\_backup\_frequency\_unit) | Frequency unit for the App Service backup. Possible values are `Day` or `Hour`. | `string` | `"Day"` | no |
| <a name="input_backup_keep_at_least_one_backup"></a> [backup\_keep\_at\_least\_one\_backup](#input\_backup\_keep\_at\_least\_one\_backup) | Should the service keep at least one backup, regardless of age of backup. | `bool` | `true` | no |
| <a name="input_backup_retention_period_in_days"></a> [backup\_retention\_period\_in\_days](#input\_backup\_retention\_period\_in\_days) | Retention in days for the App Service backup. | `number` | `30` | no |
| <a name="input_backup_storage_account_container"></a> [backup\_storage\_account\_container](#input\_backup\_storage\_account\_container) | Name of the container in the Storage Account if App Service backup is enabled | `string` | `"webapps"` | no |
| <a name="input_backup_storage_account_name"></a> [backup\_storage\_account\_name](#input\_backup\_storage\_account\_name) | Storage account name to use if App Service backup is enabled. | `string` | `null` | no |
| <a name="input_backup_storage_account_rg"></a> [backup\_storage\_account\_rg](#input\_backup\_storage\_account\_rg) | Storage account resource group to use if App Service backup is enabled. | `string` | `null` | no |
| <a name="input_client_affinity_enabled"></a> [client\_affinity\_enabled](#input\_client\_affinity\_enabled) | Client affinity activation for App Service. See documentation https://www.terraform.io/docs/providers/azurerm/r/app_service.html#client_affinity_enabled | `bool` | `false` | no |
| <a name="input_client_certificate_enabled"></a> [client\_certificate\_enabled](#input\_client\_certificate\_enabled) | Client certificate activation for App Service. See documentation https://www.terraform.io/docs/providers/azurerm/r/app_service.html#client_certificate_enabled | `bool` | `false` | no |
| <a name="input_connection_strings"></a> [connection\_strings](#input\_connection\_strings) | Connection strings for App Service. See documentation https://www.terraform.io/docs/providers/azurerm/r/app_service.html#connection_string | `list(map(string))` | `[]` | no |
| <a name="input_custom_diagnostic_settings_name"></a> [custom\_diagnostic\_settings\_name](#input\_custom\_diagnostic\_settings\_name) | Custom name of the diagnostics settings, name will be 'default' if not set. | `string` | `"default"` | no |
| <a name="input_custom_domains"></a> [custom\_domains](#input\_custom\_domains) | Custom domains and SSL certificates of the App Service. Could declare a custom domain with SSL binding. SSL certificate could be provided from an Azure Keyvault Certificate Secret or from a file with following attributes :<pre>- certificate_file:                     Path of the certificate file.<br>- certificate_password:                 Certificate password.<br>- certificate_keyvault_certificate_id:  ID of the Azure Keyvault Certificate Secret.<br>- certificate_id:                       ID of an existant certificate.</pre> | <pre>map(object({<br>    certificate_file                    = optional(string)<br>    certificate_password                = optional(string)<br>    certificate_keyvault_certificate_id = optional(string)<br>    certificate_id                      = optional(string)<br>  }))</pre> | `null` | no |
| <a name="input_default_tags_enabled"></a> [default\_tags\_enabled](#input\_default\_tags\_enabled) | Option to enable or disable default tags. | `bool` | `true` | no |
| <a name="input_docker_image"></a> [docker\_image](#input\_docker\_image) | Docker image to use for this App Service | <pre>object({<br>    registry          = string<br>    name              = string<br>    tag               = string<br>    registry_username = optional(string)<br>    registry_password = optional(string)<br>    slot_tag          = optional(string)<br>  })</pre> | `null` | no |
| <a name="input_extra_tags"></a> [extra\_tags](#input\_extra\_tags) | Extra tags to add. | `map(string)` | `{}` | no |
| <a name="input_https_only"></a> [https\_only](#input\_https\_only) | HTTPS restriction for App Service. See documentation https://www.terraform.io/docs/providers/azurerm/r/app_service.html#https_only | `bool` | `true` | no |
| <a name="input_identity"></a> [identity](#input\_identity) | Map with identity block information. | <pre>object({<br>    type         = string<br>    identity_ids = list(string)<br>  })</pre> | <pre>{<br>  "identity_ids": [],<br>  "type": "SystemAssigned"<br>}</pre> | no |
| <a name="input_ip_restriction_headers"></a> [ip\_restriction\_headers](#input\_ip\_restriction\_headers) | IPs restriction headers for App Service. See documentation https://www.terraform.io/docs/providers/azurerm/r/app_service.html#headers | `map(list(string))` | `null` | no |
| <a name="input_location"></a> [location](#input\_location) | Azure location for Function App and related resources. | `string` | `"norwayeast"` | no |
| <a name="input_location_short"></a> [location\_short](#input\_location\_short) | Short string for Azure location. | `string` | `"ne1"` | no |
| <a name="input_logs_categories"></a> [logs\_categories](#input\_logs\_categories) | Log categories to send to destinations. | `list(string)` | `null` | no |
| <a name="input_logs_destinations_ids"></a> [logs\_destinations\_ids](#input\_logs\_destinations\_ids) | List of destination resources IDs for logs diagnostic destination.<br>Can be `Storage Account`, `Log Analytics Workspace` and `Event Hub`. No more than one of each can be set.<br>If you want to specify an Azure EventHub to send logs and metrics to, you need to provide a formated string with both the EventHub Namespace authorization send ID and the EventHub name (name of the queue to use in the Namespace) separated by the `|` character. | `list(string)` | `null` | no |
| <a name="input_logs_metrics_categories"></a> [logs\_metrics\_categories](#input\_logs\_metrics\_categories) | Metrics categories to send to destinations. | `list(string)` | `null` | no |
| <a name="input_maximum_elastic_worker_count"></a> [maximum\_elastic\_worker\_count](#input\_maximum\_elastic\_worker\_count) | The maximum number of workers to use in an Elastic SKU Plan. Cannot be set unless using an Elastic SKU. | `number` | `null` | no |
| <a name="input_mount_points"></a> [mount\_points](#input\_mount\_points) | Storage Account mount points. Name is generated if not set and default type is AzureFiles. See https://www.terraform.io/docs/providers/azurerm/r/app_service.html#storage_account | `list(map(string))` | `[]` | no |
| <a name="input_name_prefix"></a> [name\_prefix](#input\_name\_prefix) | Optional prefix for the generated name | `string` | `""` | no |
| <a name="input_name_suffix"></a> [name\_suffix](#input\_name\_suffix) | Optional suffix for the generated name | `string` | `""` | no |
| <a name="input_os_type"></a> [os\_type](#input\_os\_type) | The O/S type for the App Services to be hosted in this plan. Possible values include `Windows`, `Linux`, and `Container`. | `string` | `"Linux"` | no |
| <a name="input_per_site_scaling_enabled"></a> [per\_site\_scaling\_enabled](#input\_per\_site\_scaling\_enabled) | Should Per Site Scaling be enabled. | `bool` | `false` | no |
| <a name="input_privatedns_resource_group_name"></a> [privatedns\_resource\_group\_name](#input\_privatedns\_resource\_group\_name) | Name of the resource group where the private dns records are located. | `string` | `"p-dns-pri"` | no |
| <a name="input_public_network_access_enabled"></a> [public\_network\_access\_enabled](#input\_public\_network\_access\_enabled) | Whether enable public access for the App Service. | `bool` | `false` | no |
| <a name="input_scm_authorized_ips"></a> [scm\_authorized\_ips](#input\_scm\_authorized\_ips) | SCM IPs restriction for App Service. See documentation https://www.terraform.io/docs/providers/azurerm/r/app_service.html#scm_ip_restriction | `list(string)` | `[]` | no |
| <a name="input_scm_authorized_service_tags"></a> [scm\_authorized\_service\_tags](#input\_scm\_authorized\_service\_tags) | SCM Service Tags restriction for App Service. See documentation https://www.terraform.io/docs/providers/azurerm/r/app_service.html#scm_ip_restriction | `list(string)` | `[]` | no |
| <a name="input_scm_authorized_subnet_ids"></a> [scm\_authorized\_subnet\_ids](#input\_scm\_authorized\_subnet\_ids) | SCM subnets restriction for App Service. See documentation https://www.terraform.io/docs/providers/azurerm/r/app_service.html#scm_ip_restriction | `list(string)` | `[]` | no |
| <a name="input_scm_ip_restriction_headers"></a> [scm\_ip\_restriction\_headers](#input\_scm\_ip\_restriction\_headers) | IPs restriction headers for App Service. See documentation https://www.terraform.io/docs/providers/azurerm/r/app_service.html#headers | `map(list(string))` | `null` | no |
| <a name="input_service_plan_custom_name"></a> [service\_plan\_custom\_name](#input\_service\_plan\_custom\_name) | Name of the App Service Plan, generated if not set. | `string` | `""` | no |
| <a name="input_service_plan_extra_tags"></a> [service\_plan\_extra\_tags](#input\_service\_plan\_extra\_tags) | Extra tags to add. | `map(string)` | `{}` | no |
| <a name="input_service_plan_id"></a> [service\_plan\_id](#input\_service\_plan\_id) | ID of the existing Service Plan that hosts the App Service. Leave empty to create a new plan. | `string` | `null` | no |
| <a name="input_site_config"></a> [site\_config](#input\_site\_config) | Site config for App Service. See documentation https://www.terraform.io/docs/providers/azurerm/r/app_service.html#site_config. IP restriction attribute is no more managed in this block. | `any` | `{}` | no |
| <a name="input_skip_identity_role_assignments"></a> [skip\_identity\_role\_assignments](#input\_skip\_identity\_role\_assignments) | Whether to skip the role assignments for the identity. Useful if you want to manage the role assignments yourself or if a managed identity is not yet assigned | `bool` | `false` | no |
| <a name="input_sku_name"></a> [sku\_name](#input\_sku\_name) | The SKU for the plan. Possible values include B1, B2, B3, D1, F1, FREE, I1, I2, I3, I1v2, I2v2, I3v2, P1v2, P2v2, P3v2, P1v3, P2v3, P3v3, S1, S2, S3, SHARED, EP1, EP2, EP3, WS1, WS2, and WS3. | `string` | `"B1"` | no |
| <a name="input_staging_slot_custom_app_settings"></a> [staging\_slot\_custom\_app\_settings](#input\_staging\_slot\_custom\_app\_settings) | Override staging slot with custom app settings | `map(string)` | `null` | no |
| <a name="input_staging_slot_custom_name"></a> [staging\_slot\_custom\_name](#input\_staging\_slot\_custom\_name) | Custom name of the app service slot | `string` | `null` | no |
| <a name="input_staging_slot_enabled"></a> [staging\_slot\_enabled](#input\_staging\_slot\_enabled) | Create a staging slot alongside the app service for blue/green deployment purposes. See documentation https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/app_service_slot | `bool` | `false` | no |
| <a name="input_sticky_settings"></a> [sticky\_settings](#input\_sticky\_settings) | Lists of connection strings and app settings to prevent from swapping between slots. | <pre>object({<br>    app_setting_names       = optional(list(string))<br>    connection_string_names = optional(list(string))<br>  })</pre> | `null` | no |
| <a name="input_unique"></a> [unique](#input\_unique) | Unique string to ensure uniqueness of resources. | `string` | `null` | no |
| <a name="input_use_caf_naming"></a> [use\_caf\_naming](#input\_use\_caf\_naming) | Use the Azure CAF naming provider to generate default resource name. `custom_name` override this if set. Legacy default name is used if this is set to `false`. | `bool` | `true` | no |
| <a name="input_vnet_image_pull_enabled"></a> [vnet\_image\_pull\_enabled](#input\_vnet\_image\_pull\_enabled) | Whether to enable VNet integration for image pulls. | `bool` | `false` | no |
| <a name="input_web_app_key_vault_id"></a> [web\_app\_key\_vault\_id](#input\_web\_app\_key\_vault\_id) | ID of the existing key vault to grant read access to the web app identity. | `string` | `null` | no |
| <a name="input_worker_count"></a> [worker\_count](#input\_worker\_count) | The number of Workers (instances) to be allocated. | `number` | `null` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_app_service_container"></a> [app\_service\_container](#output\_app\_service\_container) | App Service Container (Container WebApp) output object if Container is choosen. Please refer to `./modules/container-web-app/README.md` |
| <a name="output_app_service_linux"></a> [app\_service\_linux](#output\_app\_service\_linux) | App Service Linux (Linux WebApp) output object if Linux is choosen. Please refer to `./modules/linux-web-app/README.md` |
| <a name="output_app_service_windows"></a> [app\_service\_windows](#output\_app\_service\_windows) | App Service Windows (Windows WebApp) output object if Windows is choosen. Please refer to `./modules/windows-web-app/README.md` |
| <a name="output_name_suffix"></a> [name\_suffix](#output\_name\_suffix) | Suffix to append to the App Service name |
| <a name="output_service_plan"></a> [service\_plan](#output\_service\_plan) | Service Plan output object. Please refer to https://github.com/claranet/terraform-azurerm-app-service-plan/blob/master/README.md#outputs |
<!-- END_TF_DOCS -->
<!-- END DOCS -->


# Changelog
<!-- CHANGELOG MARKER -->
## 1.8.0 (2026-07-29)
* PR [#18](https://github.com/miljodir/terraform-azurerm-app-service/pull/18) - Multi-repo update: support azurerm 5.0

```
Upgrades the module's constraints to work with azurerm 5.0
Fixes breaking changes in the upgrade (if any)
```

## 1.6.4 (2025-07-11)
* PR [#15](https://github.com/miljodir/terraform-azurerm-app-service/pull/15) - Add new attribute causing issues

```
Needs to be set to true in ASE web apps
```

## 1.6.3 (2025-04-03)
* PR [#14](https://github.com/miljodir/terraform-azurerm-app-service/pull/14) - TLS1.3 in all environments

```
- **TLS: use 1.3 in all environments**
```

## 1.6.2 (2025-03-03)
* PR [#13](https://github.com/miljodir/terraform-azurerm-app-service/pull/13) - Use TLS 1.3 in test environments

```
- **Use min tls 1.3 unless in prod env**
```

## 1.6.0 (2025-02-04)
* PR [#11](https://github.com/miljodir/terraform-azurerm-app-service/pull/11) - removes dns record from module

```
removes dns record from module
```

## 1.4.4 (2025-01-28)
* PR [#8](https://github.com/miljodir/terraform-azurerm-app-service/pull/8) - ignore changes to ttl & tags on dns records

```
ignore changes to ttl & tags on dns records
```

## 1.4.3 (2025-01-15)
* PR [#7](https://github.com/miljodir/terraform-azurerm-app-service/pull/7) - ignore changes to private_dns_zone_group in private endpoint resources

```
ignore changes to private_dns_zone_group in private endpoint resources
```

## 1.4.2 (2024-11-14)
* PR [#6](https://github.com/miljodir/terraform-azurerm-app-service/pull/6) - Add name suffix variable as output

```
Since this variable is static, it can be useful when using module keys in a for_each, e.g.

resource "azurerm_role_assignment" "workload_identity_kv_secrets_user" {
  for_each = {
    for app in [module.api_app, module.admin_app] : app.name_suffix => app.app_service_windows.app_service_identity_service_principal_id
  }
  scope                = module.key_vault.key_vault.id
  principal_id         = each.value
  principal_type       = "ServicePrincipal"
  role_definition_name = "Key Vault Secrets User"
}
```

## 1.3.1 (2024-09-02)
* PR [#5](https://github.com/miljodir/terraform-azurerm-app-service/pull/5) - Ensure terraform uses azurerm 4.0 provider

```
support azurerm 4.0
```