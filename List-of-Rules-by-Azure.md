
Up to date on 17-Jun-2023

| Name | Description |
| --- | --- |
| ecc-azure-002-cis_iam_owner_roles | Custom role with Owner privileges on a subscription scope is created |
| ecc-azure-004-cis_sec_auto_provisioning | Automatic provisioning is set to "Off" in Security Center (Microsoft Defender for Cloud) |
| ecc-azure-008-cis_sa_sec_transfer_req | Storage account that allows http traffic |
| ecc-azure-009-cis_sa_private | Storage Account with publicly accessed blobs |
| ecc-azure-010-cis_sa_net_defaultAction | Storage Account accepted connections from public network |
| ecc-azure-012-cis_sa_enc | Azure Storage account data is encrypted with Microsoft Managed Key |
| ecc-azure-014-cis_db_sql_db_encryption_on | Transparent Data Encryption is disabled on SQL Database |
| ecc-azure-024-cis_db_postgresql_ssl | SSL connection is disabled on PostgreSQL servers |
| ecc-azure-032-cis_db_aad_admin | Azure Active Directory admin is not configured for Azure SQL |
| ecc-azure-050-cis_net_db_firewall | SQL instances accessible from the Internet or Azure services |
| ecc-azure-053-cis_vm_attached_disks | Managed disk attached to a VM that is not encrypted with Customer Managed Key |
| ecc-azure-054-cis_vm_unattached_disks | Unattached managed disks not encrypted with Customer Managed Key |
| ecc-azure-055-cis_key_exp_on | Key without expiration date set |
| ecc-azure-056-cis_secret_exp | Secret without expiration date set |
| ecc-azure-058-cis_aks_rbac | Kubernetes cluster without RBAC enabled |
| ecc-azure-060-cis_app_https | App Service that allows http traffic |
| ecc-azure-061-cis_app_last_tls | App Service that uses TLS version before 1.2 |
| ecc-azure-064-cis_app_ftp_disabled | App Service that allows FTP deployments |
| ecc-azure-065-cis_app_last_http | App Service without HTTP 2.0 is enabled |
| ecc-azure-069-cis_app_last_java | App Service with outdated Java version |
| ecc-azure-070-cis_app_last_python | App Service with outdated Python version |
| ecc-azure-071-cis_app_last_php | App Service with outdated PHP version |
| ecc-azure-072-cis-app-keyvaults | Azure Web App without Key Vault reference configured |
| ecc-azure-094-cis_sec_defender_servers | Azure Defender for Servers is set to "Off" |
| ecc-azure-095-cis_sec_defender_app | Azure Defender for App Service is set to "Off" |
| ecc-azure-096-cis_sec_defender_azure_sql | Azure Defender for SQL database servers is set to "Off" |
| ecc-azure-097-cis_sec_defender_sql_machines | Azure Defender for SQL servers on machines is set to "Off" |
| ecc-azure-098-cis_sec_defender_storages | Azure Defender for Storage is set to "Off" |
| ecc-azure-099-cis_sec_defender_aks | Azure Defender for Kubernetes is set to "Off" |
| ecc-azure-100-cis_sec_defender_acr | Azure Defender for Container Registries is set to "Off" |
| ecc-azure-101-cis_sec_defender_keyvaults | Azure Defender for Key Vault is set to "Off" |
| ecc-azure-102-cis_sec_defender_wdatp | WDATP integration is disabled in Microsoft Defender for Cloud |
| ecc-azure-103-cis_sec_mcas | MCAS integration is disabled in Security Center (Microsoft Defender for Cloud) |
| ecc-azure-108-cis_sa_tms | Storage account without access from/to "Trusted Microsoft Services" |
| ecc-azure-113-cis_vm_utilizing_managed_disks | Virtual machine that utilizes unmanaged disks |
| ecc-azure-116-cis_vm_endpoint_protection | Virtual machine without endpoint protection installed |
| ecc-azure-117-cis_vm_vhd_encrypted | [Legacy] Virtual machine utilizes unmanaged disks without encryption |
| ecc-azure-132-vm_wo_del_lock | Instance without deletion protection |
| ecc-azure-133-vm_wo_tags | Instance Without Any Tags |
| ecc-azure-137-storage_replication | Storage account without replication enabled |
| ecc-azure-143-asb_api_mgmt_vnet | API Management service without virtual network configured |
| ecc-azure-144-asb_aks_auth_ip_ranges | Kubernetes cluster without authorized IP access or/and exposed to the public Internet |
| ecc-azure-145-asb_cosmosdb_fw_rules | Cosmos DB accounts without firewall rules |
| ecc-azure-147-asb_cognitive_disable_public_access | Cognitive service with enabled public access |
| ecc-azure-148-asb_cognitive_disable_net_access | Cognitive service with defaultAction set to "Allow" |
| ecc-azure-149-asb_acs_not_allow_unrestr_access | Azure Container Registry which accepts connections over the Internet from hosts on any network. |
| ecc-azure-150-asb_vm_net_access_protected_by_nsg | Primary virtual machine network interface with public ip assigned without Network Security Group assignment |
| ecc-azure-151-asb_vm_disable_ip_forward | Virtual machine network interface with IP Forwarding enabled |
| ecc-azure-155-asb_mssql_public_access_disabled | Azure SQL instance with public access enabled |
| ecc-azure-158-asb_postgresql_public_access_disabled | PostgreSQL instance with public access enabled |
| ecc-azure-159-asb_sa_restrict_net_access_vnet_rules | Storage accounts without virtual network IP rules |
| ecc-azure-160-asb_nsg_assoc_subnet | Virtual network with network security groups not assigned to subnets |
| ecc-azure-162-asb_redis_cache_reside_vnet | Redis cache that does not reside in a subnet |
| ecc-azure-173-asb_postgresql_private_endpoint | PostgreSQL instance without Private Endpoint connection configured |
| ecc-azure-174-asb_sa_private_link | Storage Account without Private Endpoint connection configured |
| ecc-azure-177-asb_waf_enabled_for_app_gateway | Application Gateway without Web Application Firewall enabled |
| ecc-azure-178-asb_waf_enabled_for_front_door | Azure Front Door service without Web Application Firewall enabled |
| ecc-azure-179-asb_app_service_managed_identity | API app without Managed identity configured (both SystemAssigned and UserAssigned) |
| ecc-azure-180-asb_func_app_managed_identity | Function app without Managed identity configured (both SystemAssigned and UserAssigned) |
| ecc-azure-181-asb_web_app_managed_identity | Web app without Managed identity configured (both SystemAssigned and UserAssigned) |
| ecc-azure-182-asb_service_fabric_aad_auth | Service Frabric clusters without AAD client authentication |
| ecc-azure-183-asb_service_principals | Azure Subscription with only the "Legacy" (Classic administrators) mode |
| ecc-azure-184-asb_vm_linux_ssh_auth_req | Linux virtual machine without SSH authentication method as primary configured (Allows password authentication) |
| ecc-azure-197-asb_vm_disk_encryption_on | Virtual machine without Azure Disk Encryption configured |
| ecc-azure-199-asb_redis_ssl | SSL connection is disabled on Redis Cache |
| ecc-azure-201-asb_cosmosdb_encrypt_cmk | Cosmos DB accounts without CMK encryption configured |
| ecc-azure-203-asb_postgresql_encrypt_cmk | PostgreSQL instance without CMK encryption configured |
| ecc-azure-204-asb_cognitive_sa_encrypt_cmk | Cognitive Services without CMK encryption configured |
| ecc-azure-205-asb_acs_ecnrypted_cmk | Container Registry without CMK encryption configured |
| ecc-azure-206-asb_service_fabric_property | Service Fabric cluster without configured ClusterProtectionLevel property set to EncryptAndSign |
| ecc-azure-213-asb_lt_defender_dns | Azure Defender for DNS is set to "Off" |
| ecc-azure-214-asb_defender_arm | Azure Defender for Resource Manager is set to "Off" |
| ecc-azure-215-asb_networktraffic_linuxvm | Linux virtual machines without Dependency Agent installed |
| ecc-azure-216-asb_networktraffic_winvm | Windows virtual machines without Dependency Agent installed |
| ecc-azure-227-asb_reslogs_vmss | Virtual machine scale sets without LinuxDiagnostic or IaaSDiangostics extension installed |
| ecc-azure-228-asb_guest_extension | Virtual machine without Guest Configuration extension installed |
| ecc-azure-231-asb_vm_wo_mma | Virtual machine without MicrosoftMonitoringAgent or OmsAgentForLinux extension installed |
| ecc-azure-232-asb_vmss_wo_mma | Virtual machine scale sets without MicrosoftMonitoringAgent or OmsAgentForLinux extension installed |
| ecc-azure-234-asb_guest_extension_mi | Virtual machine with Guest Configuration extension installed without utilizing Managed Identity (SystemAssigned) |
| ecc-azure-235-asb_k8s_policy | Kubernetes cluster with Azure Policy for AKS disabled |
| ecc-azure-236-asb_cors_api | API app with CORS rule that allows every resource to access the service |
| ecc-azure-237-asb_cors_func | Function app with CORS rule that allows every resource to access the service |
| ecc-azure-238-asb_cors_web | Web app with CORS rule that allows every resource to access the service |
| ecc-azure-239-asb_certif_api | API app with 'Incoming client certificates' disabled |
| ecc-azure-240-asb_certif_web | Web app with 'Incoming client certificates' disabled |
| ecc-azure-241-asb_certif_func | Function app with 'Incoming client certificates' disabled |
| ecc-azure-256-asb_remotedebug_api | API app with Remote debugging enabled |
| ecc-azure-257-asb_remotedebug_func | Function app with Remote debugging enabled |
| ecc-azure-258-asb_remotedebug_web | Web app with Remote debugging enabled |
| ecc-azure-267-asb_java_funcapp | Function app has an outdated Java version |
| ecc-azure-270-asb_python_funcapp | Function app has an outdated Python version |
| ecc-azure-272-asb_scaleset | Virtual machine scale sets without endpoint protection installed |
| ecc-azure-278-asb_geo_postgresql | PostgreSQL instance without Geo-redundant backup |
| ecc-azure-279-aks_local_auth_disabled | Kubernetes cluster with local authentication methods enabled |
| ecc-azure-280-aks_private_clusters | Kubernetes cluster with private cluster feature disabled |
| ecc-azure-281-aks_non_vulnerable_version | Kubernetes cluster that utilizes one of the vulnerable k8s versions |
| ecc-azure-282-aks_temp_disks_and_cache_encryptedathost | Kubernetes cluster without EncryptionAtHost enabled |
| ecc-azure-284-aks_disks_encrypted | Kubernetes cluster without OS and Data disks CMK encryption configured |
| ecc-azure-286-aks_network_policy | A network policy is not in place to secure traffic between pods |
| ecc-azure-287-aks_azure_cni_networking | Azure CNI Networking is disabled |
| ecc-azure-288-aks_cluster_pool_contains_nodes | Cluster Pool contains less than 3 Nodes |
| ecc-azure-289-acr_admin_user_disabled | Admin user is enabled for Container Registry |
| ecc-azure-290-acr_resource_locks | Container Registry has no locks |
| ecc-azure-291-storage_accounts_regions |     Storage Accounts outside Europe |
| ecc-azure-294-vm_availability_set | Azure Virtual Machine is not assigned to an availability set |
| ecc-azure-295-sql_avoid_ad_admin_name | Name like 'Admin' for an Azure SQL Server Active Directory Administrator account is found |
| ecc-azure-296-sql_avoid_local_admin_name | Name like 'Admin' for an Azure SQL Server Administrator account is found |
| ecc-azure-298-function_app_service_logging | Application Service Logs are Disabled for Containerized Function Apps |
| ecc-azure-299-function_app_health_check | Health Check is disabled for your Function App |
| ecc-azure-300-app_gateway_tls_version | Application Gateway with vulnerable and outdated TLS version |
| ecc-azure-302-redis_cache_disabled_public_access | Redis Cache with enabled public access |
| ecc-azure-304-app_gateway_https | Application Gateway is using Http protocol |
| ecc-azure-305-cis_storage_account_minimum_tls | Storage account with vulnerable and outdated TLS version |
| ecc-azure-306-cis_postgresql_infrastructure_double_enc | PostgreSQL instance with disabled Infrastructure double encryption |
| ecc-azure-310-asb_defender_open_source_rds | Azure Defender for OpenSource Relational Databases is set to "Off" |
| ecc-azure-323-linux_vmss_ssh | Azure Linux virtual machines scale set doesn't use an SSH key |
| ecc-azure-327-data_factory_git_repo | Azure Data Factory doesn't use Git repository for source control |
| ecc-azure-328-data_factory_cmk | Azure data factories are not encrypted with a customer-managed key |
| ecc-azure-329-batch_cmk | Azure Batch account doesn't use key vault to encrypt data |
| ecc-azure-331-app_service_detailed_error_messages | App service with disabled detailed logging of error messages |
| ecc-azure-332-app_service_request_tracing | App service without configured failed requests tracings |
| ecc-azure-333-iot_hub_public_access | Public network access enabled for Azure IoT Hub |
| ecc-azure-334-cosmosdb_priveleged_escalation | Cosmos DB account with unrestricted write access to the management plane |
| ecc-azure-336-vmss_encryption_at_host | Virtual machine scale sets without EncryptionAtHost enabled |
| ecc-azure-337-vm_antimalware_auto_updates | Microsoft Antimalware is not configured to automatically update Virtual Machines |
| ecc-azure-339-kv_secrets_content_type | Secret without 'content_type' set |
| ecc-azure-340-appgw_waf_log4j | Application Gateway without Log4j WAF rule enabled or applied Ruleset version 3.0 or above |
| ecc-azure-342-mssql_latest_tls | Azure SQL instance with vulnerable and outdated TLS version |
| ecc-azure-353-vmss_auto_image_patching | Virtual machine scale sets without OS image autoupgrade enabled |
| ecc-azure-354-acr_anonymous_pull | Container registry with anonymous pull enabled |
| ecc-azure-357-databricks_public_access | Azure Databricks workspace with enabled public access |
| ecc-azure-365-resource_tag_api_management | API Management without tags |
| ecc-azure-367-vm_omi_vulnerability | Linux virtual machine affected to OMI vulnerability (CVE-2021-38645) |
| ecc-azure-368-vmss_omi_vulnerability | Linux virtual machine scale set affected to OMI vulnerability (CVE-2021-38645) |
| ecc-azure-369-cis_sa_infrastructure_encryption | Storage Account without Infrastructure Encryption enabled |
| ecc-azure-370-cis_cosmosdb_private_endpoint | CosmosDB account without Private Endpoint connection configured |
| ecc-azure-376-cis_defender_cosmodb | Azure Defender for CosmsoDB service is set to "Off" |
