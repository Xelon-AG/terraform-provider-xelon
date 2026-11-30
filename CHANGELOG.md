
## v1.11.0 (2026-11-25)
### Bug Fixes
* **datasource/xelon_firewall**: require exact name matches across all pages
* **resource/xelon_device**: enforce create-only script_id lifecycle
### Features
* **datasource/xelon_firewall**: add firewall data source
### Maintaining
* **deps**: bump golang.org/x/crypto from 0.58.0 to 0.59.0
* **deps**: bump github.com/Xelon-AG/xelon-sdk-go from 1.15.2 to 1.15.3
* **deps**: bump github.com/hashicorp/terraform-plugin-sdk/v2
* **deps**: bump the github-actions group across 1 directory with 2 updates
* **deps**: bump github.com/golangci/golangci-lint/v2 in /tools

## v1.10.1 (2026-10-10)
### Bug Fixes
* **resource/xelon_device**: manage ssh key assignment in place
* **resource/xelon_object_storage_bucket**: wait for versioning to be enabled
* **resource/xelon_ssh_key**: return value instead of pointer for valueType
* **resource/xelon_ssh_key**: use custom type for public key
### Maintaining
* bump go to 1.27
* **deps**: upgrade xelon-sdk-go to v1.15.2
* **deps**: bump github.com/golangci/golangci-lint/v2 in /tools
* **deps**: upgrade xelon-sdk-go to v1.15.1
* **deps**: bump github.com/golangci/golangci-lint/v2 in /tools
* **deps**: bump github.com/golangci/golangci-lint/v2 in /tools
* **deps**: bump github.com/stretchr/testify from 1.12.0 to 1.12.1
* **deps**: bump github.com/stretchr/testify from 1.11.1 to 1.12.0

## v1.10.0 (2026-08-16)
### Features
* **datasource/xelon_backup_plan**: add backup plan lookup
* **resource/xelon_device_backup**: add resource to manage backup plan assignments

## v1.9.0 (2026-08-11)
### Bug Fixes
* **resource/xelon_object_storage_bucket**: require retention for object lock
### Code Refactoring
* **resource/xelon_device**: streamline logging messages according new paved path
* **resource/xelon_device**: consolidate API-to-state mapping
### Features
* **resource/xelon_dns_soa**: add import support
* **resource/xelon_dns_soa**: add resource to manage SOA for DNS zones
### Maintaining
* **deps**: bump github.com/hashicorp/terraform-plugin-log

## v1.8.0 (2026-07-25)
### Bug Fixes
* **resource/xelon_object_storage_user**: add import support
### Code Refactoring
* **resource/xelon_object_storage_user**: add acceptance tests for import functionality
### Documentation
* **resource/xelon_object_storage_user**: update documentation for import
### Features
* **resource/xelon_tenant_user**: add resource to manage tenant users
### Maintaining
* **deps**: upgrade xelon-sdk-go to v1.14.4

## v1.7.0 (2026-07-22)
### Features
* **resource/xelon_object_storage_bucket**: add resource to manage object storage buckets
### Maintaining
* **deps**: bump the github-actions group across 1 directory with 2 updates

## v1.6.2 (2026-07-06)
### Bug Fixes
* **resource/xelon_device**: populate auto-assigned network ipv4 addresses
* **resource/xelon_device**: read assigned ipv4 addresses back into state
### Maintaining
* **deps**: bump golang.org/x/net from 0.52.0 to 0.55.0

## v1.6.1 (2026-07-05)
### Bug Fixes
* **resource/xelon_object_storage_user**: align computed field name for region replication

## v1.6.0 (2026-07-04)
### Bug Fixes
* **resource/xelon_device**: failed update for password field
* **resource/xelon_kubernetes_cluster**: fix high availability lifecycle handling
### Documentation
* **resource/xelon_dns_record**: update documentation with examples
* **resource/xelon_kubernetes_cluster**: describe high availability behavior
### Features
* **resource/xelon_dns_record**: add resource to manage dns records
* **resource/xelon_object_storage_access_key**: add resource to manage object storage access keys
* **resource/xelon_object_storage_user**: add resource to manage object storage users
### Maintaining
* **deps**: bump github.com/Xelon-AG/xelon-sdk-go from 1.13.1 to 1.13.2
* **deps**: bump the github-actions group across 1 directory with 3 updates
* **deps**: upgrade xelon-sdk-go to v1.13.1
* **deps**: bump github.com/golangci/golangci-lint/v2 in /tools
* **deps**: bump the github-actions group with 2 updates
* **gh-actions**: run acceptance tests parallel for all terraform version matrix
* **gh-actions**: pin gh-actions to specific versions via hash

## v1.5.1 (2026-06-15)
### Bug Fixes
* **datasource/xelon_kubernetes_cluster**: add data source to fetch k8s and talos configurations

## v1.5.0 (2026-06-11)
### Bug Fixes
* **datasource/xelon_xks_cluster_versions**: add latest attribute for talos and k8s versions
* **deps**: upgrade xelon-sdk-go to v1.9.1
* **resource/xelon_kubernetes_cluster**: handle control plane changes
* **resource/xelon_kubernetes_cluster**: remove ephemeral kube_config_raw attribute
### Code Refactoring
* **datasource/xelon_kubernetes_cluster_versions**: rename xks to kubernetes
* **resource/xelon_kubernetes_cluster**: rename resource
### Documentation
* **resource/xelon_kubernetes_cluster**: update documentation
### Features
* **datasource/xelon_template**: enhance filtering with cloud_id and most_recent options
* **datasource/xelon_xks_cluster_versions**: add new data source for k8s cluster versions
* **resource/xelon_kubernetes_node_pool**: add new resource to manage kubernetes node pool
* **resource/xelon_xks_cluster**: add new resource to manage kubernetes clusters
### Maintaining
* **actions**: update terraform versions in acceptance tests matrix

## v1.4.0 (2026-05-04)
### Documentation
* **resource/xelon_dns_zone**: update documentation
### Features
* **resource/xelon_dns_zone**: add new resource to manage dns zones
### Maintaining
* **deps**: upgrade hashicorp dependencies to latest stable versions
* **tools**: upgrade tool dependencies to latest stable versions

## v1.3.2 (2026-04-16)
### Bug Fixes
* **deps**: upgrade xelon-sdk-go to v1.5.1

## v1.3.1 (2026-04-03)
### Bug Fixes
* **resource/xelon_device**: use new state to track device in-flight operations
### Maintaining
* **actions**: bump github actions to latest stable versions
* **actions**: run acceptance tests only on pull requests
* **release**: remove ReleaseNotes slack block because of escaping issue

## v1.3.0 (2026-03-23)
### Bug Fixes
* **resource/xelon_device**: make attributes required depending on user_data
* **resource/xelon_device**: handle resizing for primary and swap disk
### Features
* **resource/xelon_device**: add attributes to enable CPU and RAM hotplug functionality
### Maintaining
* **slack**: fix issue with invalid characters in blocks

## v1.2.1 (2026-03-17)
### Bug Fixes
* **resource/xelon_device**: deprecate enable_monitoring attribute
### Maintaining
* don't use blocks for release announcements in Slack

## v1.2.0 (2026-03-12)
### Features
* **resource/xelon_device**: add user_data field for cloud-init support

## v1.1.0 (2026-01-19)
### Bug Fixes
* **resource/xelon_persistent_storage**: wait for formatting completion after storage extension
### Documentation
* **datasource/xelon_persistent_storage**: update documenation
* **resource/xelon_persistent_storage**: update documenation
### Features
* **datasource/xelon_persistent_storage**: add new data source for persistent storages
* **resource/xelon_persistent_storage**: add new resource for persistent storages
### Maintaining
* enable release announcements in Slack
* aling naming for device status checks
* **deps**: update terraform-plugin-testing to v1.14.0
* **deps**: update terraform-plugin-framework to v1.17.0
* **deps**: update xelon-sdk-go to v1.2.0
* **resource/xelon_iso**: fix broken acctest for iso resources
* **tools**: update golangci-lint to v2.8.0

## v1.0.1 (2025-12-09)
### Bug Fixes
* **resource/xelon_iso**: use status field for waiting check if ISO is ready
### Maintaining
* **datasource/xelon_iso**: add acceptance tests
* **datasource/xelon_ssh_key**: add acceptance tests
* **deps**: update xelon-sdk-go to v1.1.1
* **resource/xelon_iso**: add acceptance tests

## v1.0.0 (2025-11-29)
### Bug Fixes
* **datasource/xelon_network**: isolate model for cloud representation
* **datasource/xelon_tenant**: add parent and type attributes
* **deps**: upgrade xelon-sdk-go to v1.1.0
### Documentation
* update terraform version in readme
* **datasource/xelon_iso**: update documentation for data source
* **datasource/xelon_load_balancer**: update documentation
* **datasource/xelon_template**: update documentation with examples
* **datasource/xelon_tenant**: update documentation
* **resource/xelon_iso**: update documentation for resource
* **resource/xelon_template**: update documentation with examples
### Features
* **datasource/xelon_iso**: add new data source for custom ISOs
* **datasource/xelon_load_balancer**: add new datasource using v2 endpoint
* **datasource/xelon_template**: add new data source for custom templates
* **resource/xelon_iso**: add new resource for custom ISOs
* **resource/xelon_template**: add new resource for custom templates
### Maintaining
* **goreleaser**: exclude windows_arm_6 from builds

## v1.0.0-rc14 (2025-11-26)
### Bug Fixes
* **datasource/xelon_cloud**: add cloud type attribute
### Documentation
* **datasource/xelon_ssh_key**: add examples for ssh key filtering
### Features
* remove terraform SDKv2 and mux provider
* **datasource/xelon_ssh_key**: use v2 endpoints for ssh keys
### Maintaining
* align file names for all datasources
* **ci**: bump terraform matrix for acceptance tests
* **deps**: update hashicorp dependencies to latest versions
* **tools**: sync golangci config with scaffolding repo
* **tools**: migrate golangci-lint to v2

## v1.0.0-rc13 (2025-05-15)
### Bug Fixes
* **resource/xelon_network**: make optional attributes computed

## v1.0.0-rc12 (2025-04-23)
### Bug Fixes
* **resource/xelon_load_balancer_forwarding_rule**: use correct backend type for forwarding rule id
### Documentation
* **resource/xelon_firewall**: add example snippet
### Features
* **resource/xelon_firewall**: allow to specify external network and ip address
* **resource/xelon_load_balancer**: allow to specify external network and ip address

## v1.0.0-rc11 (2025-04-07)
### Documentation
* **resource/xelon_firewall_forwarding_rule**: generate documentation with example
### Features
* **resource/xelon_firewall_forwarding_rule**: add new resource to create forwarding rules for firewalls

## v1.0.0-rc10 (2025-03-24)
### Documentation
* **resource/xelon_firewall**: update documentation
### Features
* **resource/xelon_firewall**: add new resource to manage firewalls

## v1.0.0-rc9 (2025-03-19)
### Bug Fixes
* **resource/xelon_load_balancer**: change type for assigned devices
### Documentation
* **resource/xelon_load_balancer_forwarding_rule**: generate documentation with example
### Features
* **resource/xelon_load_balancer**: allow to assign devices to load balancer
* **resource/xelon_load_balancer_forwarding_rule**: add new resource to create forwarding rules

## v1.0.0-rc8 (2025-03-14)
### Bug Fixes
* **resource/xelon_load_balancer**: make network_id mandatory
### Features
* **resource/xelon_load_balancer**: use v2 sdk endpoints

## v1.0.0-rc7 (2025-02-13)
### Bug Fixes
* **resource/xelon_network**: make required attributes configurable for LAN and WAN type
### Features
* **resource/xelon_device**: update required and optional attributes for network config
* **resource/xelon_network**: use api v2 for create/update WAN networks

## v1.0.0-rc6 (2025-02-11)
### Bug Fixes
* **datasource/xelon_tenant**: do not search by name for current tenant
* **resource/xelon_device**: re-create device if template is changed
### Documentation
* fix formatting in template examples
### Features
* **datasource/xelon_tenant**: use v2 endpoints for clouds

## v1.0.0-rc5 (2025-02-10)
### Bug Fixes
* **datasource/xelon_network**: fetch missing properties after listing network
### Documentation
* **datasource/xelon_network**: add examples for network filtering
### Features
* **datasource/xelon_cloud**: use v2 endpoints for clouds

## v1.0.0-rc4 (2025-02-09)
### Features
* **resource/xelon_network**: use v2 sdk to create LAN networks
### Maintaining
* **deps**: upgrade hashicorp dependencies to latest versions

## v1.0.0-rc3 (2025-02-07)
### Bug Fixes
* **resource/xelon_device**: relax check for power state and fresh created devices
### Features
* **resource/xelon_device**: add optional fields for device

## v1.0.0-rc2 (2025-02-05)
### Bug Fixes
* **resource/xelon_device**: improve check for powered and ready state
* **resource/xelon_device**: make password sensitive
### Documentation
* **resource/xelon_device**: update documentation for network block

## v1.0.0-rc1 (2025-02-05)
### Features
* **resource/xelon_device**: use xelon-sdk-go v2 endpoint
### Maintaining
* update goreleaser deprecated properties

## v1.0.0-rc0 (2025-02-03)
### Bug Fixes
* resolve panic issue with SDKv2 resource import
* **lint**: replace depcreated exportloopref linter
* **linter**: resolve golangci-lint issues
* **resource/xelon_network**: use correct attributes for cloud
### Documentation
* re-generate docs after tfplugindocs update
### Features
* **datasource/xelon_network**: use xelon-sdk-go v2 endpoint
* **resource/xelon_ssh_key**: add acceptance tests
* **resource/xelon_ssh_key**: migrate ssh key resource to framework
### Maintaining
* disable SDKv2 sweeper
* configure acceptance test matrix for terraform
* **deps**: update terraform-plugin-framework-validators to v0.13.0
* **deps**: update xelon-sdk-go to v0.14.1
* **deps**: upgrade dependencies to latest stable versions
* **gh-actions**: upgrade github actions to latest stable versions
* **tools**: upgrade golangci-lint to v1.63.4
* **tools**: upgrade terraform-plugin-docs to v0.20.1
* **tools**: upgrade tools dependencies to latest stable versions

## v0.7.0 (2023-03-13)
### Code Refactoring
* standardize logging by resource methods
### Documentation
* describe optional envvars for provider configuration
### Features
* **datasource/xelon_network**: add new data source for networks
* **provider**: make framework usable
### Maintaining
* update template for pull requests
* upgrade protocol version from 5 to 6
* add template for GitHub pull requests
* add template for GitHub issues
* log info when configuring SDK client
* replace deprecated GoReleaser options

## v0.6.2 (2023-02-24)
### Maintaining
* **deps**: bump golang.org/x/net from 0.6.0 to 0.7.0
* **deps**: upgrade dependencies
* **tools**: upgrade tools dependencies

## v0.6.1 (2023-01-01)
### Documentation
* generate examples for all resources

## v0.6.0 (2022-12-31)
### Features
* **datasource/xelon_cloud**: add new data source for clouds
### Maintaining
* upgrade xelon-sdk-go to v0.12.0

## v0.5.1 (2022-12-30)
### Maintaining
* run sweepers in GitHub actions after acceptance tests
* add sweepers to cleanup leftover infrastructure

## v0.5.0 (2022-12-30)
### Features
* **resource/xelon_network**: add new resource for networks
### Maintaining
* upgrade xelon-sdk-go to v0.11.0
* execute acceptance tests by pull request checks
* **resource/xelon_network**: add acceptance tests
* **resource/xelon_ssh_key**: verify if key exists when executing acceptance tests
* **resource/xelon_ssh_key**: enable acceptance tests

## v0.4.0 (2022-12-27)
### Features
* **resource/xelon_persistent_storage**: implement extending storage by update method
* **resource/xelon_persistent_storage**: add new resource for persistent storages
### Maintaining
* upgrade xelon-sdk-go to v0.10.1

## v0.3.0 (2022-12-26)
### Features
* add client_id support for config
* **datasource/xelon_tenant**: add new data source for organizations

## v0.2.0 (2022-12-23)
### Documentation
* generate provider documentation with tfplugindocs
* fix provider links for registry
### Features
* **resource/xelon_device**: add new resource for devices

## v0.1.0 (2022-12-02)
### Features
* **resource/xelon_ssh_key**: add new resource for ssh keys
### Maintaining
* add GitHub release workflow
* inject provider version via ldflags
* use goreleaser to build executables
* upgrade xelon-sdk-go to v0.7.0
* use tools-as-dependency pattern for dev dependencies
* replace logging with tflog package
* use GitHub actions for running unit tests
