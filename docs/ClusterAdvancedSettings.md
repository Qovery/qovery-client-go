# ClusterAdvancedSettings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AwsCloudwatchEksLogsRetentionDays** | Pointer to **int32** | Set the number of retention days for EKS Cloudwatch logs | [optional] 
**AwsCloudwatchEksLogsTypes** | Pointer to **[]string** | EKS control plane log types exported to CloudWatch. Defaults to all log types. Use an empty array to disable exports. Redeploy the cluster for changes to take effect. | [optional] [default to ["api","audit","authenticator","controllerManager","scheduler"]]
**AwsVpcEnableS3FlowLogs** | Pointer to **bool** | Enable flow logs for on the VPC and store them in an S3 bucket | [optional] 
**AwsVpcFlowLogsRetentionDays** | Pointer to **int32** | Set the number of retention days for flow logs. Disable with value \&quot;0\&quot; | [optional] 
**AwsVpcEnableNatGatewaySecondaryEip** | Pointer to **bool** | Enable a secondary Elastic IP per NAT Gateway, increasing the number of outbound public IPs. Useful for services with IP-based rate limits. | [optional] 
**LokiLogRetentionInWeek** | Pointer to **int32** | For how long in week loki is going to keep logs of your applications | [optional] 
**LokiDeploymentMode** | Pointer to **string** | Loki deployment topology. \&quot;single_binary\&quot; runs Loki as one pod; \&quot;simple_scalable\&quot; splits it into separate write, read, and backend components for larger clusters. | [optional] 
**LokiSingleBinaryCpuRequestM** | Pointer to **int32** | CPU request (in milli-CPU) for the Loki pod when running in single_binary mode. | [optional] 
**LokiSingleBinaryCpuLimitM** | Pointer to **int32** | CPU limit (in milli-CPU) for the Loki pod when running in single_binary mode. | [optional] 
**LokiSingleBinaryMemoryRequestMib** | Pointer to **int32** | Memory request (in MiB) for the Loki pod when running in single_binary mode. | [optional] 
**LokiSingleBinaryMemoryLimitMib** | Pointer to **int32** | Memory limit (in MiB) for the Loki pod when running in single_binary mode. | [optional] 
**LokiWriteCpuRequestM** | Pointer to **int32** | CPU request (in milli-CPU) for the Loki write component when running in simple_scalable mode. | [optional] 
**LokiWriteCpuLimitM** | Pointer to **int32** | CPU limit (in milli-CPU) for the Loki write component when running in simple_scalable mode. | [optional] 
**LokiWriteMemoryRequestMib** | Pointer to **int32** | Memory request (in MiB) for the Loki write component when running in simple_scalable mode. | [optional] 
**LokiWriteMemoryLimitMib** | Pointer to **int32** | Memory limit (in MiB) for the Loki write component when running in simple_scalable mode. | [optional] 
**LokiReadCpuRequestM** | Pointer to **int32** | CPU request (in milli-CPU) for the Loki read component when running in simple_scalable mode. | [optional] 
**LokiReadCpuLimitM** | Pointer to **int32** | CPU limit (in milli-CPU) for the Loki read component when running in simple_scalable mode. | [optional] 
**LokiReadMemoryRequestMib** | Pointer to **int32** | Memory request (in MiB) for the Loki read component when running in simple_scalable mode. | [optional] 
**LokiReadMemoryLimitMib** | Pointer to **int32** | Memory limit (in MiB) for the Loki read component when running in simple_scalable mode. | [optional] 
**LokiBackendCpuRequestM** | Pointer to **int32** | CPU request (in milli-CPU) for the Loki backend component when running in simple_scalable mode. | [optional] 
**LokiBackendCpuLimitM** | Pointer to **int32** | CPU limit (in milli-CPU) for the Loki backend component when running in simple_scalable mode. | [optional] 
**LokiBackendMemoryRequestMib** | Pointer to **int32** | Memory request (in MiB) for the Loki backend component when running in simple_scalable mode. | [optional] 
**LokiBackendMemoryLimitMib** | Pointer to **int32** | Memory limit (in MiB) for the Loki backend component when running in simple_scalable mode. | [optional] 
**RegistryImageRetentionTime** | Pointer to **int32** | Configure the number of seconds before cleaning images in the registry | [optional] 
**CloudProviderContainerRegistryTags** | Pointer to **map[string]string** | Add additional tags on the cluster dedicated registry | [optional] 
**AwsEksEnableAlbController** | Pointer to **bool** | Enable the AWS ALB controller to manage the load balancer for the cluster. Note: Changing this feature will create a 10 min max downtime on your application&#39;s public access (time to delete, replace and propagate DNS of the new load balancer) and will requiere to update all services with TCP/UDP open ports. | [optional] [default to true]
**AwsEksEnableEfsAddon** | Pointer to **bool** | Enable the AWS EFS CSI driver EKS add-on to provision EFS-backed persistent volumes on the cluster. | [optional] [default to false]
**AwsEksEfsThroughputMode** | Pointer to **string** | EFS throughput mode. \&quot;elastic\&quot; scales automatically (pay-per-use), \&quot;bursting\&quot; uses burst credits based on file system size, \&quot;provisioned\&quot; requires a fixed throughput value. | [optional] [default to "elastic"]
**AwsEksEfsPerformanceMode** | Pointer to **string** | EFS performance mode. \&quot;generalPurpose\&quot; offers lowest latency (recommended). \&quot;maxIO\&quot; provides higher aggregate throughput for highly parallelized workloads. Cannot be changed after creation. | [optional] [default to "generalPurpose"]
**AwsEksEfsTransitionToIa** | Pointer to **string** | Lifecycle policy to transition files to Infrequent Access (IA) storage after the specified period. IA storage costs less but has a per-read charge. Empty string disables the policy. | [optional] [default to "AFTER_30_DAYS"]
**LoadBalancerSize** | Pointer to **string** | Select the size of the main load_balancer (only effective for Scaleway) | [optional] 
**ClusterZonesCount** | Pointer to **int32** | Number of availability zones the cluster nodes run in. A value below 3 is only accepted on AWS EKS clusters with Karpenter, Azure AKS clusters and Scaleway Kapsule clusters. Production clusters run in 2 or 3 zones: a single zone is refused on a production cluster, and a cluster created with a single zone can&#39;t be switched to production. AWS: nodes and NAT gateways run in the first zones of the region. The VPC keeps all its subnets in every zone, so managed databases are not affected; the private subnets of the other zones route through the first zone&#39;s NAT gateway. Azure: subnets, NAT gateways and node pools are created in the first zones of the region. Scaleway: node pools are created in the cluster zone first, where the public gateway runs. It can only be set before the first deployment of the cluster. When absent, it defaults to 3, which keeps the current zone layout.  | [optional] [default to 3]
**DatabasePostgresqlDenyAnyAccess** | Pointer to **bool** | Deny public access to any PostgreSQL database | [optional] 
**DatabasePostgresqlAllowedCidrs** | Pointer to **[]string** | List of CIDRs allowed to access the PostgreSQL database | [optional] 
**DatabaseMysqlDenyAnyAccess** | Pointer to **bool** | Deny public access to any MySql database | [optional] 
**DatabaseMysqlAllowedCidrs** | Pointer to **[]string** | List of CIDRs allowed to access the MySql database | [optional] 
**DatabaseMongodbDenyAnyAccess** | Pointer to **bool** | Deny public access to any MongoDB/DocumentDB database | [optional] 
**DatabaseMongodbAllowedCidrs** | Pointer to **[]string** | List of CIDRs allowed to access the MongoDB/DocumentDB database | [optional] 
**DatabaseRedisDenyAnyAccess** | Pointer to **bool** | Deny public access to any Redis database | [optional] 
**DatabaseRedisAllowedCidrs** | Pointer to **[]string** | List of CIDRs allowed to access the Redis database | [optional] 
**AwsIamAdminGroup** | Pointer to **string** | AWS IAM group name with cluster access | [optional] 
**AwsEksEc2MetadataImds** | Pointer to **string** | Specify the [IMDS](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-metadata.html) version you want to use:   * &#x60;required&#x60;: IMDS V2 only   * &#x60;optional&#x60;: IMDS V1 + V2  | [optional] 
**AwsEksEc2MetadataHopLimit** | Pointer to **int32** | AWS EKS only. IMDSv2 response hop limit of the nodes Qovery creates for the cluster (managed node groups and Karpenter node classes). &#x60;2&#x60;: pods can get a metadata token and read the node&#39;s IAM role credentials. &#x60;1&#x60;: pods outside the host network get no metadata token, so they can&#39;t read the node&#39;s IAM role credentials, instance metadata or user data. Not covered: host-network, privileged, host-PID and host-path pods. &#x60;1&#x60; requires &#x60;aws.eks.ec2.metadata_imds&#x60; set to &#x60;required&#x60; and is refused on other cluster kinds. Pods that use the node&#39;s role, including through &#x60;aws.eks.node_iam_policy_arns&#x60;, must move to IRSA or EKS Pod Identity first. Nodes get it when they are replaced: managed node groups during the cluster update, Karpenter nodes after it, within the node pools&#39; disruption budgets. Changing it either way replaces every node. When absent, it is 2.  | [optional] [default to 2]
**AwsEksVpcCniEnablePolicyEventLogs** | Pointer to **string** | AWS EKS only, Kubernetes 1.34 or later. Turns on the VPC CNI network policy agent&#39;s event logs, written on each node to &#x60;/var/log/aws-routed-eni/network-policy-agent.log&#x60; (not sent to CloudWatch). Send the value as a string (&#x60;\&quot;true\&quot;&#x60;, not &#x60;true&#x60;). Applied on the next cluster update, which restarts the &#x60;aws-node&#x60; pods on every node. &#x60;deny-only&#x60; is not available yet.  | [optional] [default to "false"]
**AwsEksVpcCniNetworkPolicyLogLevel** | Pointer to **string** | AWS EKS only. Log level of the VPC CNI network policy agent, applied only when &#x60;aws.eks.vpc_cni.enable_policy_event_logs&#x60; is &#x60;\&quot;true\&quot;&#x60;. At &#x60;info&#x60; the agent logs denied connections; &#x60;debug&#x60; also logs accepted ones. While event logs are on, changing the level restarts the &#x60;aws-node&#x60; pods on every node at the next cluster update.  | [optional] [default to "info"]
**AwsEksVpcCniEnablePodSecurityGroups** | Pointer to **string** | AWS EKS with Karpenter only, Kubernetes 1.34 or later. Turns on security groups for pods on the VPC CNI, so a &#x60;SecurityGroupPolicy&#x60; deployed in an environment gives its pods their own security group. Send the value as a string (&#x60;\&quot;true\&quot;&#x60;, not &#x60;true&#x60;). Applied on the next cluster update, which restarts the &#x60;aws-node&#x60; pods on every node. Before relying on it to isolate a database, block pod access to the instance metadata service in every environment of the cluster: see the documentation. Turning it off is breaking: recreated pods lose their own security group.  | [optional] [default to "false"]
**AwsEksEc2Ami** | Pointer to **string** | Select the AMI to use for EKS worker nodes (Karpenter only):   * &#x60;AmazonLinux2&#x60;: Amazon Linux 2   * &#x60;AmazonLinux2023&#x60;: Amazon Linux 2023 (default)   * &#x60;Bottlerocket&#x60;: Bottlerocket OS   * &#x60;ami-xxx&#x60; or &#x60;my-custom-ami-*&#x60;: A custom AMI ID or name pattern (assumes AL2023-based)   * &#x60;al2:ami-xxx&#x60;: A custom AMI based on Amazon Linux 2   * &#x60;al2023:ami-xxx&#x60;: A custom AMI based on Amazon Linux 2023   * &#x60;bottlerocket:ami-xxx&#x60;: A custom AMI based on Bottlerocket  | [optional] [default to "AmazonLinux2023"]
**AwsEksKarpenterPrivatePoolCpuManagerPolicyStatic** | Pointer to **bool** | Run the kubelet with &#x60;cpuManagerPolicy: static&#x60; on the private node pool (Karpenter only). Guaranteed pods with an integer CPU request get dedicated cores, so tools that size their worker count from the CPU affinity mask see the pod&#39;s CPUs instead of the whole host. Only has an effect on clusters where Qovery has enabled the private node pool, with AL2023 or Bottlerocket nodes. Ignored otherwise. Changing it replaces every node of that pool.  | [optional] [default to false]
**AwsEksKarpenterPreferencePolicy** | Pointer to **string** | AWS EKS with Karpenter only. How Karpenter treats soft scheduling preferences (preferred node and pod affinities and anti-affinities, &#x60;ScheduleAnyway&#x60; topology spread constraints) when it provisions and consolidates nodes. &#x60;Respect&#x60; (default) treats them as requirements, relaxed only when a pod can&#39;t be scheduled otherwise; &#x60;Ignore&#x60; lets Karpenter pack pods onto fewer nodes, the way kube-scheduler would place them. Cluster-wide: it also applies to Qovery&#39;s own components (Envoy, nginx, CoreDNS), whose replicas can end up on one node or in one zone. Applied on the next cluster deploy, which restarts the Karpenter controller. Not available on catalog-managed clusters: the key is not returned and is not kept if sent.  | [optional] [default to "Respect"]
**PlecoResourcesTtl** | Pointer to **int32** |  | [optional] 
**RegistryMirroringMode** | Pointer to [**RegistryMirroringModeEnum**](RegistryMirroringModeEnum.md) |  | [optional] [default to REGISTRYMIRRORINGMODEENUM_SERVICE]
**NginxVcpuRequestInMilliCpu** | Pointer to **int32** | vcpu request in millicores | [optional] 
**NginxVcpuLimitInMilliCpu** | Pointer to **int32** | vcpu limit in millicores | [optional] 
**NginxMemoryRequestInMib** | Pointer to **int32** | memory request in MiB | [optional] 
**NginxMemoryLimitInMib** | Pointer to **int32** | memory limit in MiB | [optional] 
**EnvoyGatewayApiHttpRequestTimeoutSeconds** | Pointer to **NullableInt32** | Sets the default request timeout (in seconds) applied to Gateway API routes when the service does not override it. | [optional] 
**EnvoyGatewayApiHttpConnectionIdleTimeoutSeconds** | Pointer to **NullableInt32** | Sets the default idle connection timeout (in seconds) applied to Gateway API routes when the service does not override it. | [optional] 
**EnvoyGatewayApiRetryNumRetries** | Pointer to **NullableInt32** | Sets the default number of retry attempts applied to Gateway API routes when the service does not override it. | [optional] 
**EnvoyGatewayApiRetryRetryOn** | Pointer to **NullableString** | Default comma-separated retry triggers applied to Gateway API routes when the service does not override them. | [optional] 
**EnvoyGatewayApiRetryHttpStatusCodes** | Pointer to **NullableString** | Default comma-separated HTTP status codes (100..599) retried when retry_on includes retriable-status-codes. | [optional] 
**EnvoyGatewayApiRetryPerTryTimeoutSeconds** | Pointer to **NullableInt32** | Sets the default timeout (in seconds) applied to each retry attempt when the service does not override it. | [optional] 
**EnvoyGatewayApiHttpMaxRequestHeadersCount** | Pointer to **NullableInt32** | Maximum number of request headers the cluster&#39;s public gateway accepts (Envoy &#x60;max_headers_count&#x60;). When null or absent, Envoy&#39;s default of 100 applies. A request with more headers gets a 431 response on HTTP/1.1 and a stream reset on HTTP/2. Applies on the next cluster deploy, not on an environment deploy. Setting or unsetting it drains the open connections on the cluster&#39;s public gateway. Only on managed AWS, GCP, Scaleway and Azure clusters with &#x60;k8s.deploy_api_gateway&#x60; set to true. Not available on catalog-managed clusters: the key is not returned and is not kept if sent. The total request header size limit (60 KiB) still applies.  | [optional] 
**EnvoyEnablePostQuantumKeyExchange** | Pointer to **bool** | Offer the hybrid post-quantum TLS key exchange X25519MLKEM768 to clients on the cluster&#39;s Envoy Gateway listeners, before X25519 and P-256. When false or absent, only X25519 and P-256 are offered. Applies on cluster deploy; environments whose services have several custom domains, a wildcard domain, or more than one public HTTP/gRPC port, with a Qovery-generated certificate, need a redeploy. Changing it makes long-lived connections (WebSocket, gRPC, SSE) on the affected listeners reconnect once. Not available on catalog-managed clusters: the key is not returned and is not kept if sent.  | [optional] [default to false]
**EnvoyProxyVcpuRequestInMilliCpu** | Pointer to **NullableInt32** | CPU request, in millicores, of each Envoy proxy behind the cluster&#39;s public gateway. It sizes neither the Envoy Gateway controller (&#x60;envoy.vcpu.*&#x60;) nor any other Gateway. When null or absent, Envoy Gateway&#39;s default request of 100m applies, also when other &#x60;envoy.proxy.*&#x60; keys are set. Applies on the next cluster deploy, not on an environment deploy. Setting it, or changing it while an &#x60;envoy.proxy.*&#x60; key stays set, rolls the proxies, starting the new ones before the old ones stop. Clearing the last &#x60;envoy.proxy.*&#x60; key rolls them back to Envoy Gateway&#39;s defaults with Kubernetes&#39; default rolling update, which can stop up to 25% of the proxies before new ones are ready. Only on managed AWS, GCP, Scaleway and Azure clusters with &#x60;k8s.deploy_api_gateway&#x60; set to true. Not available on catalog-managed clusters: the key is not returned and is not kept if sent.  | [optional] 
**EnvoyProxyMemoryRequestInMib** | Pointer to **NullableInt32** | Memory request, in MiB, of each Envoy proxy behind the cluster&#39;s public gateway. It sizes neither the Envoy Gateway controller (&#x60;envoy.memory.*&#x60;) nor any other Gateway. When null or absent, Envoy Gateway&#39;s default request of 512Mi applies, also when other &#x60;envoy.proxy.*&#x60; keys are set. Applies on the next cluster deploy, not on an environment deploy. Setting it, or changing it while an &#x60;envoy.proxy.*&#x60; key stays set, rolls the proxies, starting the new ones before the old ones stop. Clearing the last &#x60;envoy.proxy.*&#x60; key rolls them back to Envoy Gateway&#39;s defaults with Kubernetes&#39; default rolling update, which can stop up to 25% of the proxies before new ones are ready. Only on managed AWS, GCP, Scaleway and Azure clusters with &#x60;k8s.deploy_api_gateway&#x60; set to true. Not available on catalog-managed clusters: the key is not returned and is not kept if sent.  | [optional] 
**EnvoyProxyMemoryLimitInMib** | Pointer to **NullableInt32** | Memory limit, in MiB, of each Envoy proxy behind the cluster&#39;s public gateway. It sizes neither the Envoy Gateway controller (&#x60;envoy.memory.*&#x60;) nor any other Gateway. When null or absent, the proxies have no memory limit. When set, a proxy that uses more memory than the limit is restarted. Must be at least &#x60;envoy.proxy.memory.request_in_mib&#x60; when both are set. Applies on the next cluster deploy, not on an environment deploy. Setting it, or changing it while an &#x60;envoy.proxy.*&#x60; key stays set, rolls the proxies, starting the new ones before the old ones stop. Clearing the last &#x60;envoy.proxy.*&#x60; key rolls them back to Envoy Gateway&#39;s defaults with Kubernetes&#39; default rolling update, which can stop up to 25% of the proxies before new ones are ready. Only on managed AWS, GCP, Scaleway and Azure clusters with &#x60;k8s.deploy_api_gateway&#x60; set to true. Not available on catalog-managed clusters: the key is not returned and is not kept if sent.  | [optional] 
**NginxHpaCpuUtilizationPercentageThreshold** | Pointer to **int32** | hpa cpu threshold in percentage | [optional] 
**NginxHpaMinNumberInstances** | Pointer to **int32** | hpa minimum number of instances | [optional] 
**NginxHpaMaxNumberInstances** | Pointer to **int32** | hpa maximum number of instances | [optional] 
**StorageclassFastSsd** | Pointer to **string** | storage class name to use to provision pvc | [optional] 
**QoveryStaticIpMode** | Pointer to **bool** | To limit public access from the internet to your Kubernetes cluster endpoint. You can define whitelisted CIDR in k8s.api.allowed_public_access_cidrs. | [optional] 
**K8sApiAllowedPublicAccessCidrs** | Pointer to **[]string** | Set custom sources to public access endpoint. Use CIDR notation to specify an IP address range  (for example, [&#39;203.0.113.5/32&#39;,&#39;203.0.100/32&#39;]) | [optional] 
**K8sApiPodAccessEnabled** | Pointer to **bool** | Lets members with the shell or port-forward right on an environment open a shell or a port-forward to one of its pods through the cluster&#39;s Kubernetes API, instead of the Qovery relay (&#x60;qovery shell --direct&#x60;, &#x60;qovery port-forward --direct&#x60;). Takes effect after a cluster update, then one redeploy of each environment. Direct pod access must also be turned on for the organization. Only managed AWS EKS clusters, not catalog-managed, on Kubernetes 1.30 or later use it: other clusters ignore it and stay on the relay. Laptops must reach the cluster&#39;s API endpoint: see &#x60;qovery.static_ip_mode&#x60; and &#x60;k8s.api.allowed_public_access_cidrs&#x60;. When false or absent, &#x60;POST /service/{serviceId}/podAccessCredential&#x60; answers 409 with reason &#x60;setting_off&#x60; (&#x60;flag_off&#x60; first, when the organization doesn&#39;t have direct pod access), and every shell and port-forward goes through the relay.  | [optional] [default to false]
**NetworkIsolationNewEnvironmentsIsolated** | Pointer to **bool** | Whether environments created on this cluster start with &#x60;isolated: true&#x60;. Read only when an environment is created: changing it never changes existing environments. Clones and preview environments copy their source instead, and environments discovered by ArgoCD start with &#x60;false&#x60;. Saving &#x60;true&#x60; answers 400 on cluster kinds that don&#39;t support isolation (supported: managed AWS EKS, Azure AKS, GCP GKE and Scaleway Kapsule). Turning it on (from &#x60;false&#x60; to &#x60;true&#x60;) also answers 400 while the cluster&#39;s engine doesn&#39;t apply isolation yet; saving &#x60;true&#x60; again is accepted. Not used on catalog-managed clusters.  | [optional] [default to false]
**NetworkIsolationDisableAllPolicies** | Pointer to **bool** | The cluster-wide off switch for environment network isolation. When true, Qovery removes every isolation NetworkPolicy it created on the cluster at the next cluster deploy, and at each environment&#39;s next deploy or restart, whatever the environment&#39;s &#x60;isolated&#x60; says. Also available on catalog-managed clusters.  | [optional] [default to false]
**NetworkIsolationAllowedNamespaces** | Pointer to **[]string** | Namespaces whose pods may open connections to isolated environments, for example the namespace of a monitoring agent. Not used on catalog-managed clusters. Saving the list answers 400 when it has: * more than 50 entries, or the same name twice; * a name that isn&#39;t a DNS-1123 label: at most 63 lowercase letters, digits and &#x60;-&#x60;, starting and ending with a letter or a digit; * a system namespace, since Qovery&#39;s own components are already allowed: &#x60;qovery&#x60;, &#x60;kube-system&#x60;, &#x60;kube-public&#x60;, &#x60;kube-node-lease&#x60;, &#x60;prometheus&#x60;, &#x60;logging&#x60;, &#x60;cert-manager&#x60;, &#x60;nginx-ingress&#x60;, and the other namespaces Qovery installs its components in; * a name in the form of a Qovery environment namespace: starting with &#x60;z&#x60;, 8 hexadecimal characters and &#x60;-&#x60;, with or without an &#x60;env-&#x60; prefix.  | [optional] [default to []]
**NetworkIsolationAllowedCidrs** | Pointer to **[]string** | IP ranges allowed to open connections to isolated environments, IPv4 or IPv6 in CIDR notation. Not used on catalog-managed clusters. Saving the list answers 400 when it has: * more than 50 entries, or the same range twice; * a range that isn&#39;t in CIDR notation, or isn&#39;t in canonical form: no host bits set (&#x60;10.0.0.0/8&#x60;, not &#x60;10.1.2.3/8&#x60;), no leading zeros, and IPv6 in its shortest lowercase form; * a &#x60;/0&#x60; range, which holds every address; * an IPv6 range that overlaps the IPv4-mapped range &#x60;::ffff:0:0/96&#x60;: list IPv4 ranges in IPv4 notation; * on EKS, a range that overlaps the cluster&#39;s VPC range, in either direction: the cluster&#39;s nodes and pods take their addresses there.  On other providers, and on a cluster in your own VPC, Qovery doesn&#39;t know every range the cluster uses: don&#39;t list a range that holds the cluster&#39;s nodes, pods or services. On AWS, the engine checks the VPC overlap again, and an isolated deploy fails on an entry it refuses.  | [optional] [default to []]

## Methods

### NewClusterAdvancedSettings

`func NewClusterAdvancedSettings() *ClusterAdvancedSettings`

NewClusterAdvancedSettings instantiates a new ClusterAdvancedSettings object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewClusterAdvancedSettingsWithDefaults

`func NewClusterAdvancedSettingsWithDefaults() *ClusterAdvancedSettings`

NewClusterAdvancedSettingsWithDefaults instantiates a new ClusterAdvancedSettings object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAwsCloudwatchEksLogsRetentionDays

`func (o *ClusterAdvancedSettings) GetAwsCloudwatchEksLogsRetentionDays() int32`

GetAwsCloudwatchEksLogsRetentionDays returns the AwsCloudwatchEksLogsRetentionDays field if non-nil, zero value otherwise.

### GetAwsCloudwatchEksLogsRetentionDaysOk

`func (o *ClusterAdvancedSettings) GetAwsCloudwatchEksLogsRetentionDaysOk() (*int32, bool)`

GetAwsCloudwatchEksLogsRetentionDaysOk returns a tuple with the AwsCloudwatchEksLogsRetentionDays field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsCloudwatchEksLogsRetentionDays

`func (o *ClusterAdvancedSettings) SetAwsCloudwatchEksLogsRetentionDays(v int32)`

SetAwsCloudwatchEksLogsRetentionDays sets AwsCloudwatchEksLogsRetentionDays field to given value.

### HasAwsCloudwatchEksLogsRetentionDays

`func (o *ClusterAdvancedSettings) HasAwsCloudwatchEksLogsRetentionDays() bool`

HasAwsCloudwatchEksLogsRetentionDays returns a boolean if a field has been set.

### GetAwsCloudwatchEksLogsTypes

`func (o *ClusterAdvancedSettings) GetAwsCloudwatchEksLogsTypes() []string`

GetAwsCloudwatchEksLogsTypes returns the AwsCloudwatchEksLogsTypes field if non-nil, zero value otherwise.

### GetAwsCloudwatchEksLogsTypesOk

`func (o *ClusterAdvancedSettings) GetAwsCloudwatchEksLogsTypesOk() (*[]string, bool)`

GetAwsCloudwatchEksLogsTypesOk returns a tuple with the AwsCloudwatchEksLogsTypes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsCloudwatchEksLogsTypes

`func (o *ClusterAdvancedSettings) SetAwsCloudwatchEksLogsTypes(v []string)`

SetAwsCloudwatchEksLogsTypes sets AwsCloudwatchEksLogsTypes field to given value.

### HasAwsCloudwatchEksLogsTypes

`func (o *ClusterAdvancedSettings) HasAwsCloudwatchEksLogsTypes() bool`

HasAwsCloudwatchEksLogsTypes returns a boolean if a field has been set.

### GetAwsVpcEnableS3FlowLogs

`func (o *ClusterAdvancedSettings) GetAwsVpcEnableS3FlowLogs() bool`

GetAwsVpcEnableS3FlowLogs returns the AwsVpcEnableS3FlowLogs field if non-nil, zero value otherwise.

### GetAwsVpcEnableS3FlowLogsOk

`func (o *ClusterAdvancedSettings) GetAwsVpcEnableS3FlowLogsOk() (*bool, bool)`

GetAwsVpcEnableS3FlowLogsOk returns a tuple with the AwsVpcEnableS3FlowLogs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsVpcEnableS3FlowLogs

`func (o *ClusterAdvancedSettings) SetAwsVpcEnableS3FlowLogs(v bool)`

SetAwsVpcEnableS3FlowLogs sets AwsVpcEnableS3FlowLogs field to given value.

### HasAwsVpcEnableS3FlowLogs

`func (o *ClusterAdvancedSettings) HasAwsVpcEnableS3FlowLogs() bool`

HasAwsVpcEnableS3FlowLogs returns a boolean if a field has been set.

### GetAwsVpcFlowLogsRetentionDays

`func (o *ClusterAdvancedSettings) GetAwsVpcFlowLogsRetentionDays() int32`

GetAwsVpcFlowLogsRetentionDays returns the AwsVpcFlowLogsRetentionDays field if non-nil, zero value otherwise.

### GetAwsVpcFlowLogsRetentionDaysOk

`func (o *ClusterAdvancedSettings) GetAwsVpcFlowLogsRetentionDaysOk() (*int32, bool)`

GetAwsVpcFlowLogsRetentionDaysOk returns a tuple with the AwsVpcFlowLogsRetentionDays field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsVpcFlowLogsRetentionDays

`func (o *ClusterAdvancedSettings) SetAwsVpcFlowLogsRetentionDays(v int32)`

SetAwsVpcFlowLogsRetentionDays sets AwsVpcFlowLogsRetentionDays field to given value.

### HasAwsVpcFlowLogsRetentionDays

`func (o *ClusterAdvancedSettings) HasAwsVpcFlowLogsRetentionDays() bool`

HasAwsVpcFlowLogsRetentionDays returns a boolean if a field has been set.

### GetAwsVpcEnableNatGatewaySecondaryEip

`func (o *ClusterAdvancedSettings) GetAwsVpcEnableNatGatewaySecondaryEip() bool`

GetAwsVpcEnableNatGatewaySecondaryEip returns the AwsVpcEnableNatGatewaySecondaryEip field if non-nil, zero value otherwise.

### GetAwsVpcEnableNatGatewaySecondaryEipOk

`func (o *ClusterAdvancedSettings) GetAwsVpcEnableNatGatewaySecondaryEipOk() (*bool, bool)`

GetAwsVpcEnableNatGatewaySecondaryEipOk returns a tuple with the AwsVpcEnableNatGatewaySecondaryEip field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsVpcEnableNatGatewaySecondaryEip

`func (o *ClusterAdvancedSettings) SetAwsVpcEnableNatGatewaySecondaryEip(v bool)`

SetAwsVpcEnableNatGatewaySecondaryEip sets AwsVpcEnableNatGatewaySecondaryEip field to given value.

### HasAwsVpcEnableNatGatewaySecondaryEip

`func (o *ClusterAdvancedSettings) HasAwsVpcEnableNatGatewaySecondaryEip() bool`

HasAwsVpcEnableNatGatewaySecondaryEip returns a boolean if a field has been set.

### GetLokiLogRetentionInWeek

`func (o *ClusterAdvancedSettings) GetLokiLogRetentionInWeek() int32`

GetLokiLogRetentionInWeek returns the LokiLogRetentionInWeek field if non-nil, zero value otherwise.

### GetLokiLogRetentionInWeekOk

`func (o *ClusterAdvancedSettings) GetLokiLogRetentionInWeekOk() (*int32, bool)`

GetLokiLogRetentionInWeekOk returns a tuple with the LokiLogRetentionInWeek field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLokiLogRetentionInWeek

`func (o *ClusterAdvancedSettings) SetLokiLogRetentionInWeek(v int32)`

SetLokiLogRetentionInWeek sets LokiLogRetentionInWeek field to given value.

### HasLokiLogRetentionInWeek

`func (o *ClusterAdvancedSettings) HasLokiLogRetentionInWeek() bool`

HasLokiLogRetentionInWeek returns a boolean if a field has been set.

### GetLokiDeploymentMode

`func (o *ClusterAdvancedSettings) GetLokiDeploymentMode() string`

GetLokiDeploymentMode returns the LokiDeploymentMode field if non-nil, zero value otherwise.

### GetLokiDeploymentModeOk

`func (o *ClusterAdvancedSettings) GetLokiDeploymentModeOk() (*string, bool)`

GetLokiDeploymentModeOk returns a tuple with the LokiDeploymentMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLokiDeploymentMode

`func (o *ClusterAdvancedSettings) SetLokiDeploymentMode(v string)`

SetLokiDeploymentMode sets LokiDeploymentMode field to given value.

### HasLokiDeploymentMode

`func (o *ClusterAdvancedSettings) HasLokiDeploymentMode() bool`

HasLokiDeploymentMode returns a boolean if a field has been set.

### GetLokiSingleBinaryCpuRequestM

`func (o *ClusterAdvancedSettings) GetLokiSingleBinaryCpuRequestM() int32`

GetLokiSingleBinaryCpuRequestM returns the LokiSingleBinaryCpuRequestM field if non-nil, zero value otherwise.

### GetLokiSingleBinaryCpuRequestMOk

`func (o *ClusterAdvancedSettings) GetLokiSingleBinaryCpuRequestMOk() (*int32, bool)`

GetLokiSingleBinaryCpuRequestMOk returns a tuple with the LokiSingleBinaryCpuRequestM field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLokiSingleBinaryCpuRequestM

`func (o *ClusterAdvancedSettings) SetLokiSingleBinaryCpuRequestM(v int32)`

SetLokiSingleBinaryCpuRequestM sets LokiSingleBinaryCpuRequestM field to given value.

### HasLokiSingleBinaryCpuRequestM

`func (o *ClusterAdvancedSettings) HasLokiSingleBinaryCpuRequestM() bool`

HasLokiSingleBinaryCpuRequestM returns a boolean if a field has been set.

### GetLokiSingleBinaryCpuLimitM

`func (o *ClusterAdvancedSettings) GetLokiSingleBinaryCpuLimitM() int32`

GetLokiSingleBinaryCpuLimitM returns the LokiSingleBinaryCpuLimitM field if non-nil, zero value otherwise.

### GetLokiSingleBinaryCpuLimitMOk

`func (o *ClusterAdvancedSettings) GetLokiSingleBinaryCpuLimitMOk() (*int32, bool)`

GetLokiSingleBinaryCpuLimitMOk returns a tuple with the LokiSingleBinaryCpuLimitM field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLokiSingleBinaryCpuLimitM

`func (o *ClusterAdvancedSettings) SetLokiSingleBinaryCpuLimitM(v int32)`

SetLokiSingleBinaryCpuLimitM sets LokiSingleBinaryCpuLimitM field to given value.

### HasLokiSingleBinaryCpuLimitM

`func (o *ClusterAdvancedSettings) HasLokiSingleBinaryCpuLimitM() bool`

HasLokiSingleBinaryCpuLimitM returns a boolean if a field has been set.

### GetLokiSingleBinaryMemoryRequestMib

`func (o *ClusterAdvancedSettings) GetLokiSingleBinaryMemoryRequestMib() int32`

GetLokiSingleBinaryMemoryRequestMib returns the LokiSingleBinaryMemoryRequestMib field if non-nil, zero value otherwise.

### GetLokiSingleBinaryMemoryRequestMibOk

`func (o *ClusterAdvancedSettings) GetLokiSingleBinaryMemoryRequestMibOk() (*int32, bool)`

GetLokiSingleBinaryMemoryRequestMibOk returns a tuple with the LokiSingleBinaryMemoryRequestMib field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLokiSingleBinaryMemoryRequestMib

`func (o *ClusterAdvancedSettings) SetLokiSingleBinaryMemoryRequestMib(v int32)`

SetLokiSingleBinaryMemoryRequestMib sets LokiSingleBinaryMemoryRequestMib field to given value.

### HasLokiSingleBinaryMemoryRequestMib

`func (o *ClusterAdvancedSettings) HasLokiSingleBinaryMemoryRequestMib() bool`

HasLokiSingleBinaryMemoryRequestMib returns a boolean if a field has been set.

### GetLokiSingleBinaryMemoryLimitMib

`func (o *ClusterAdvancedSettings) GetLokiSingleBinaryMemoryLimitMib() int32`

GetLokiSingleBinaryMemoryLimitMib returns the LokiSingleBinaryMemoryLimitMib field if non-nil, zero value otherwise.

### GetLokiSingleBinaryMemoryLimitMibOk

`func (o *ClusterAdvancedSettings) GetLokiSingleBinaryMemoryLimitMibOk() (*int32, bool)`

GetLokiSingleBinaryMemoryLimitMibOk returns a tuple with the LokiSingleBinaryMemoryLimitMib field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLokiSingleBinaryMemoryLimitMib

`func (o *ClusterAdvancedSettings) SetLokiSingleBinaryMemoryLimitMib(v int32)`

SetLokiSingleBinaryMemoryLimitMib sets LokiSingleBinaryMemoryLimitMib field to given value.

### HasLokiSingleBinaryMemoryLimitMib

`func (o *ClusterAdvancedSettings) HasLokiSingleBinaryMemoryLimitMib() bool`

HasLokiSingleBinaryMemoryLimitMib returns a boolean if a field has been set.

### GetLokiWriteCpuRequestM

`func (o *ClusterAdvancedSettings) GetLokiWriteCpuRequestM() int32`

GetLokiWriteCpuRequestM returns the LokiWriteCpuRequestM field if non-nil, zero value otherwise.

### GetLokiWriteCpuRequestMOk

`func (o *ClusterAdvancedSettings) GetLokiWriteCpuRequestMOk() (*int32, bool)`

GetLokiWriteCpuRequestMOk returns a tuple with the LokiWriteCpuRequestM field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLokiWriteCpuRequestM

`func (o *ClusterAdvancedSettings) SetLokiWriteCpuRequestM(v int32)`

SetLokiWriteCpuRequestM sets LokiWriteCpuRequestM field to given value.

### HasLokiWriteCpuRequestM

`func (o *ClusterAdvancedSettings) HasLokiWriteCpuRequestM() bool`

HasLokiWriteCpuRequestM returns a boolean if a field has been set.

### GetLokiWriteCpuLimitM

`func (o *ClusterAdvancedSettings) GetLokiWriteCpuLimitM() int32`

GetLokiWriteCpuLimitM returns the LokiWriteCpuLimitM field if non-nil, zero value otherwise.

### GetLokiWriteCpuLimitMOk

`func (o *ClusterAdvancedSettings) GetLokiWriteCpuLimitMOk() (*int32, bool)`

GetLokiWriteCpuLimitMOk returns a tuple with the LokiWriteCpuLimitM field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLokiWriteCpuLimitM

`func (o *ClusterAdvancedSettings) SetLokiWriteCpuLimitM(v int32)`

SetLokiWriteCpuLimitM sets LokiWriteCpuLimitM field to given value.

### HasLokiWriteCpuLimitM

`func (o *ClusterAdvancedSettings) HasLokiWriteCpuLimitM() bool`

HasLokiWriteCpuLimitM returns a boolean if a field has been set.

### GetLokiWriteMemoryRequestMib

`func (o *ClusterAdvancedSettings) GetLokiWriteMemoryRequestMib() int32`

GetLokiWriteMemoryRequestMib returns the LokiWriteMemoryRequestMib field if non-nil, zero value otherwise.

### GetLokiWriteMemoryRequestMibOk

`func (o *ClusterAdvancedSettings) GetLokiWriteMemoryRequestMibOk() (*int32, bool)`

GetLokiWriteMemoryRequestMibOk returns a tuple with the LokiWriteMemoryRequestMib field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLokiWriteMemoryRequestMib

`func (o *ClusterAdvancedSettings) SetLokiWriteMemoryRequestMib(v int32)`

SetLokiWriteMemoryRequestMib sets LokiWriteMemoryRequestMib field to given value.

### HasLokiWriteMemoryRequestMib

`func (o *ClusterAdvancedSettings) HasLokiWriteMemoryRequestMib() bool`

HasLokiWriteMemoryRequestMib returns a boolean if a field has been set.

### GetLokiWriteMemoryLimitMib

`func (o *ClusterAdvancedSettings) GetLokiWriteMemoryLimitMib() int32`

GetLokiWriteMemoryLimitMib returns the LokiWriteMemoryLimitMib field if non-nil, zero value otherwise.

### GetLokiWriteMemoryLimitMibOk

`func (o *ClusterAdvancedSettings) GetLokiWriteMemoryLimitMibOk() (*int32, bool)`

GetLokiWriteMemoryLimitMibOk returns a tuple with the LokiWriteMemoryLimitMib field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLokiWriteMemoryLimitMib

`func (o *ClusterAdvancedSettings) SetLokiWriteMemoryLimitMib(v int32)`

SetLokiWriteMemoryLimitMib sets LokiWriteMemoryLimitMib field to given value.

### HasLokiWriteMemoryLimitMib

`func (o *ClusterAdvancedSettings) HasLokiWriteMemoryLimitMib() bool`

HasLokiWriteMemoryLimitMib returns a boolean if a field has been set.

### GetLokiReadCpuRequestM

`func (o *ClusterAdvancedSettings) GetLokiReadCpuRequestM() int32`

GetLokiReadCpuRequestM returns the LokiReadCpuRequestM field if non-nil, zero value otherwise.

### GetLokiReadCpuRequestMOk

`func (o *ClusterAdvancedSettings) GetLokiReadCpuRequestMOk() (*int32, bool)`

GetLokiReadCpuRequestMOk returns a tuple with the LokiReadCpuRequestM field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLokiReadCpuRequestM

`func (o *ClusterAdvancedSettings) SetLokiReadCpuRequestM(v int32)`

SetLokiReadCpuRequestM sets LokiReadCpuRequestM field to given value.

### HasLokiReadCpuRequestM

`func (o *ClusterAdvancedSettings) HasLokiReadCpuRequestM() bool`

HasLokiReadCpuRequestM returns a boolean if a field has been set.

### GetLokiReadCpuLimitM

`func (o *ClusterAdvancedSettings) GetLokiReadCpuLimitM() int32`

GetLokiReadCpuLimitM returns the LokiReadCpuLimitM field if non-nil, zero value otherwise.

### GetLokiReadCpuLimitMOk

`func (o *ClusterAdvancedSettings) GetLokiReadCpuLimitMOk() (*int32, bool)`

GetLokiReadCpuLimitMOk returns a tuple with the LokiReadCpuLimitM field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLokiReadCpuLimitM

`func (o *ClusterAdvancedSettings) SetLokiReadCpuLimitM(v int32)`

SetLokiReadCpuLimitM sets LokiReadCpuLimitM field to given value.

### HasLokiReadCpuLimitM

`func (o *ClusterAdvancedSettings) HasLokiReadCpuLimitM() bool`

HasLokiReadCpuLimitM returns a boolean if a field has been set.

### GetLokiReadMemoryRequestMib

`func (o *ClusterAdvancedSettings) GetLokiReadMemoryRequestMib() int32`

GetLokiReadMemoryRequestMib returns the LokiReadMemoryRequestMib field if non-nil, zero value otherwise.

### GetLokiReadMemoryRequestMibOk

`func (o *ClusterAdvancedSettings) GetLokiReadMemoryRequestMibOk() (*int32, bool)`

GetLokiReadMemoryRequestMibOk returns a tuple with the LokiReadMemoryRequestMib field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLokiReadMemoryRequestMib

`func (o *ClusterAdvancedSettings) SetLokiReadMemoryRequestMib(v int32)`

SetLokiReadMemoryRequestMib sets LokiReadMemoryRequestMib field to given value.

### HasLokiReadMemoryRequestMib

`func (o *ClusterAdvancedSettings) HasLokiReadMemoryRequestMib() bool`

HasLokiReadMemoryRequestMib returns a boolean if a field has been set.

### GetLokiReadMemoryLimitMib

`func (o *ClusterAdvancedSettings) GetLokiReadMemoryLimitMib() int32`

GetLokiReadMemoryLimitMib returns the LokiReadMemoryLimitMib field if non-nil, zero value otherwise.

### GetLokiReadMemoryLimitMibOk

`func (o *ClusterAdvancedSettings) GetLokiReadMemoryLimitMibOk() (*int32, bool)`

GetLokiReadMemoryLimitMibOk returns a tuple with the LokiReadMemoryLimitMib field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLokiReadMemoryLimitMib

`func (o *ClusterAdvancedSettings) SetLokiReadMemoryLimitMib(v int32)`

SetLokiReadMemoryLimitMib sets LokiReadMemoryLimitMib field to given value.

### HasLokiReadMemoryLimitMib

`func (o *ClusterAdvancedSettings) HasLokiReadMemoryLimitMib() bool`

HasLokiReadMemoryLimitMib returns a boolean if a field has been set.

### GetLokiBackendCpuRequestM

`func (o *ClusterAdvancedSettings) GetLokiBackendCpuRequestM() int32`

GetLokiBackendCpuRequestM returns the LokiBackendCpuRequestM field if non-nil, zero value otherwise.

### GetLokiBackendCpuRequestMOk

`func (o *ClusterAdvancedSettings) GetLokiBackendCpuRequestMOk() (*int32, bool)`

GetLokiBackendCpuRequestMOk returns a tuple with the LokiBackendCpuRequestM field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLokiBackendCpuRequestM

`func (o *ClusterAdvancedSettings) SetLokiBackendCpuRequestM(v int32)`

SetLokiBackendCpuRequestM sets LokiBackendCpuRequestM field to given value.

### HasLokiBackendCpuRequestM

`func (o *ClusterAdvancedSettings) HasLokiBackendCpuRequestM() bool`

HasLokiBackendCpuRequestM returns a boolean if a field has been set.

### GetLokiBackendCpuLimitM

`func (o *ClusterAdvancedSettings) GetLokiBackendCpuLimitM() int32`

GetLokiBackendCpuLimitM returns the LokiBackendCpuLimitM field if non-nil, zero value otherwise.

### GetLokiBackendCpuLimitMOk

`func (o *ClusterAdvancedSettings) GetLokiBackendCpuLimitMOk() (*int32, bool)`

GetLokiBackendCpuLimitMOk returns a tuple with the LokiBackendCpuLimitM field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLokiBackendCpuLimitM

`func (o *ClusterAdvancedSettings) SetLokiBackendCpuLimitM(v int32)`

SetLokiBackendCpuLimitM sets LokiBackendCpuLimitM field to given value.

### HasLokiBackendCpuLimitM

`func (o *ClusterAdvancedSettings) HasLokiBackendCpuLimitM() bool`

HasLokiBackendCpuLimitM returns a boolean if a field has been set.

### GetLokiBackendMemoryRequestMib

`func (o *ClusterAdvancedSettings) GetLokiBackendMemoryRequestMib() int32`

GetLokiBackendMemoryRequestMib returns the LokiBackendMemoryRequestMib field if non-nil, zero value otherwise.

### GetLokiBackendMemoryRequestMibOk

`func (o *ClusterAdvancedSettings) GetLokiBackendMemoryRequestMibOk() (*int32, bool)`

GetLokiBackendMemoryRequestMibOk returns a tuple with the LokiBackendMemoryRequestMib field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLokiBackendMemoryRequestMib

`func (o *ClusterAdvancedSettings) SetLokiBackendMemoryRequestMib(v int32)`

SetLokiBackendMemoryRequestMib sets LokiBackendMemoryRequestMib field to given value.

### HasLokiBackendMemoryRequestMib

`func (o *ClusterAdvancedSettings) HasLokiBackendMemoryRequestMib() bool`

HasLokiBackendMemoryRequestMib returns a boolean if a field has been set.

### GetLokiBackendMemoryLimitMib

`func (o *ClusterAdvancedSettings) GetLokiBackendMemoryLimitMib() int32`

GetLokiBackendMemoryLimitMib returns the LokiBackendMemoryLimitMib field if non-nil, zero value otherwise.

### GetLokiBackendMemoryLimitMibOk

`func (o *ClusterAdvancedSettings) GetLokiBackendMemoryLimitMibOk() (*int32, bool)`

GetLokiBackendMemoryLimitMibOk returns a tuple with the LokiBackendMemoryLimitMib field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLokiBackendMemoryLimitMib

`func (o *ClusterAdvancedSettings) SetLokiBackendMemoryLimitMib(v int32)`

SetLokiBackendMemoryLimitMib sets LokiBackendMemoryLimitMib field to given value.

### HasLokiBackendMemoryLimitMib

`func (o *ClusterAdvancedSettings) HasLokiBackendMemoryLimitMib() bool`

HasLokiBackendMemoryLimitMib returns a boolean if a field has been set.

### GetRegistryImageRetentionTime

`func (o *ClusterAdvancedSettings) GetRegistryImageRetentionTime() int32`

GetRegistryImageRetentionTime returns the RegistryImageRetentionTime field if non-nil, zero value otherwise.

### GetRegistryImageRetentionTimeOk

`func (o *ClusterAdvancedSettings) GetRegistryImageRetentionTimeOk() (*int32, bool)`

GetRegistryImageRetentionTimeOk returns a tuple with the RegistryImageRetentionTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegistryImageRetentionTime

`func (o *ClusterAdvancedSettings) SetRegistryImageRetentionTime(v int32)`

SetRegistryImageRetentionTime sets RegistryImageRetentionTime field to given value.

### HasRegistryImageRetentionTime

`func (o *ClusterAdvancedSettings) HasRegistryImageRetentionTime() bool`

HasRegistryImageRetentionTime returns a boolean if a field has been set.

### GetCloudProviderContainerRegistryTags

`func (o *ClusterAdvancedSettings) GetCloudProviderContainerRegistryTags() map[string]string`

GetCloudProviderContainerRegistryTags returns the CloudProviderContainerRegistryTags field if non-nil, zero value otherwise.

### GetCloudProviderContainerRegistryTagsOk

`func (o *ClusterAdvancedSettings) GetCloudProviderContainerRegistryTagsOk() (*map[string]string, bool)`

GetCloudProviderContainerRegistryTagsOk returns a tuple with the CloudProviderContainerRegistryTags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCloudProviderContainerRegistryTags

`func (o *ClusterAdvancedSettings) SetCloudProviderContainerRegistryTags(v map[string]string)`

SetCloudProviderContainerRegistryTags sets CloudProviderContainerRegistryTags field to given value.

### HasCloudProviderContainerRegistryTags

`func (o *ClusterAdvancedSettings) HasCloudProviderContainerRegistryTags() bool`

HasCloudProviderContainerRegistryTags returns a boolean if a field has been set.

### GetAwsEksEnableAlbController

`func (o *ClusterAdvancedSettings) GetAwsEksEnableAlbController() bool`

GetAwsEksEnableAlbController returns the AwsEksEnableAlbController field if non-nil, zero value otherwise.

### GetAwsEksEnableAlbControllerOk

`func (o *ClusterAdvancedSettings) GetAwsEksEnableAlbControllerOk() (*bool, bool)`

GetAwsEksEnableAlbControllerOk returns a tuple with the AwsEksEnableAlbController field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsEksEnableAlbController

`func (o *ClusterAdvancedSettings) SetAwsEksEnableAlbController(v bool)`

SetAwsEksEnableAlbController sets AwsEksEnableAlbController field to given value.

### HasAwsEksEnableAlbController

`func (o *ClusterAdvancedSettings) HasAwsEksEnableAlbController() bool`

HasAwsEksEnableAlbController returns a boolean if a field has been set.

### GetAwsEksEnableEfsAddon

`func (o *ClusterAdvancedSettings) GetAwsEksEnableEfsAddon() bool`

GetAwsEksEnableEfsAddon returns the AwsEksEnableEfsAddon field if non-nil, zero value otherwise.

### GetAwsEksEnableEfsAddonOk

`func (o *ClusterAdvancedSettings) GetAwsEksEnableEfsAddonOk() (*bool, bool)`

GetAwsEksEnableEfsAddonOk returns a tuple with the AwsEksEnableEfsAddon field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsEksEnableEfsAddon

`func (o *ClusterAdvancedSettings) SetAwsEksEnableEfsAddon(v bool)`

SetAwsEksEnableEfsAddon sets AwsEksEnableEfsAddon field to given value.

### HasAwsEksEnableEfsAddon

`func (o *ClusterAdvancedSettings) HasAwsEksEnableEfsAddon() bool`

HasAwsEksEnableEfsAddon returns a boolean if a field has been set.

### GetAwsEksEfsThroughputMode

`func (o *ClusterAdvancedSettings) GetAwsEksEfsThroughputMode() string`

GetAwsEksEfsThroughputMode returns the AwsEksEfsThroughputMode field if non-nil, zero value otherwise.

### GetAwsEksEfsThroughputModeOk

`func (o *ClusterAdvancedSettings) GetAwsEksEfsThroughputModeOk() (*string, bool)`

GetAwsEksEfsThroughputModeOk returns a tuple with the AwsEksEfsThroughputMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsEksEfsThroughputMode

`func (o *ClusterAdvancedSettings) SetAwsEksEfsThroughputMode(v string)`

SetAwsEksEfsThroughputMode sets AwsEksEfsThroughputMode field to given value.

### HasAwsEksEfsThroughputMode

`func (o *ClusterAdvancedSettings) HasAwsEksEfsThroughputMode() bool`

HasAwsEksEfsThroughputMode returns a boolean if a field has been set.

### GetAwsEksEfsPerformanceMode

`func (o *ClusterAdvancedSettings) GetAwsEksEfsPerformanceMode() string`

GetAwsEksEfsPerformanceMode returns the AwsEksEfsPerformanceMode field if non-nil, zero value otherwise.

### GetAwsEksEfsPerformanceModeOk

`func (o *ClusterAdvancedSettings) GetAwsEksEfsPerformanceModeOk() (*string, bool)`

GetAwsEksEfsPerformanceModeOk returns a tuple with the AwsEksEfsPerformanceMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsEksEfsPerformanceMode

`func (o *ClusterAdvancedSettings) SetAwsEksEfsPerformanceMode(v string)`

SetAwsEksEfsPerformanceMode sets AwsEksEfsPerformanceMode field to given value.

### HasAwsEksEfsPerformanceMode

`func (o *ClusterAdvancedSettings) HasAwsEksEfsPerformanceMode() bool`

HasAwsEksEfsPerformanceMode returns a boolean if a field has been set.

### GetAwsEksEfsTransitionToIa

`func (o *ClusterAdvancedSettings) GetAwsEksEfsTransitionToIa() string`

GetAwsEksEfsTransitionToIa returns the AwsEksEfsTransitionToIa field if non-nil, zero value otherwise.

### GetAwsEksEfsTransitionToIaOk

`func (o *ClusterAdvancedSettings) GetAwsEksEfsTransitionToIaOk() (*string, bool)`

GetAwsEksEfsTransitionToIaOk returns a tuple with the AwsEksEfsTransitionToIa field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsEksEfsTransitionToIa

`func (o *ClusterAdvancedSettings) SetAwsEksEfsTransitionToIa(v string)`

SetAwsEksEfsTransitionToIa sets AwsEksEfsTransitionToIa field to given value.

### HasAwsEksEfsTransitionToIa

`func (o *ClusterAdvancedSettings) HasAwsEksEfsTransitionToIa() bool`

HasAwsEksEfsTransitionToIa returns a boolean if a field has been set.

### GetLoadBalancerSize

`func (o *ClusterAdvancedSettings) GetLoadBalancerSize() string`

GetLoadBalancerSize returns the LoadBalancerSize field if non-nil, zero value otherwise.

### GetLoadBalancerSizeOk

`func (o *ClusterAdvancedSettings) GetLoadBalancerSizeOk() (*string, bool)`

GetLoadBalancerSizeOk returns a tuple with the LoadBalancerSize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLoadBalancerSize

`func (o *ClusterAdvancedSettings) SetLoadBalancerSize(v string)`

SetLoadBalancerSize sets LoadBalancerSize field to given value.

### HasLoadBalancerSize

`func (o *ClusterAdvancedSettings) HasLoadBalancerSize() bool`

HasLoadBalancerSize returns a boolean if a field has been set.

### GetClusterZonesCount

`func (o *ClusterAdvancedSettings) GetClusterZonesCount() int32`

GetClusterZonesCount returns the ClusterZonesCount field if non-nil, zero value otherwise.

### GetClusterZonesCountOk

`func (o *ClusterAdvancedSettings) GetClusterZonesCountOk() (*int32, bool)`

GetClusterZonesCountOk returns a tuple with the ClusterZonesCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterZonesCount

`func (o *ClusterAdvancedSettings) SetClusterZonesCount(v int32)`

SetClusterZonesCount sets ClusterZonesCount field to given value.

### HasClusterZonesCount

`func (o *ClusterAdvancedSettings) HasClusterZonesCount() bool`

HasClusterZonesCount returns a boolean if a field has been set.

### GetDatabasePostgresqlDenyAnyAccess

`func (o *ClusterAdvancedSettings) GetDatabasePostgresqlDenyAnyAccess() bool`

GetDatabasePostgresqlDenyAnyAccess returns the DatabasePostgresqlDenyAnyAccess field if non-nil, zero value otherwise.

### GetDatabasePostgresqlDenyAnyAccessOk

`func (o *ClusterAdvancedSettings) GetDatabasePostgresqlDenyAnyAccessOk() (*bool, bool)`

GetDatabasePostgresqlDenyAnyAccessOk returns a tuple with the DatabasePostgresqlDenyAnyAccess field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDatabasePostgresqlDenyAnyAccess

`func (o *ClusterAdvancedSettings) SetDatabasePostgresqlDenyAnyAccess(v bool)`

SetDatabasePostgresqlDenyAnyAccess sets DatabasePostgresqlDenyAnyAccess field to given value.

### HasDatabasePostgresqlDenyAnyAccess

`func (o *ClusterAdvancedSettings) HasDatabasePostgresqlDenyAnyAccess() bool`

HasDatabasePostgresqlDenyAnyAccess returns a boolean if a field has been set.

### GetDatabasePostgresqlAllowedCidrs

`func (o *ClusterAdvancedSettings) GetDatabasePostgresqlAllowedCidrs() []string`

GetDatabasePostgresqlAllowedCidrs returns the DatabasePostgresqlAllowedCidrs field if non-nil, zero value otherwise.

### GetDatabasePostgresqlAllowedCidrsOk

`func (o *ClusterAdvancedSettings) GetDatabasePostgresqlAllowedCidrsOk() (*[]string, bool)`

GetDatabasePostgresqlAllowedCidrsOk returns a tuple with the DatabasePostgresqlAllowedCidrs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDatabasePostgresqlAllowedCidrs

`func (o *ClusterAdvancedSettings) SetDatabasePostgresqlAllowedCidrs(v []string)`

SetDatabasePostgresqlAllowedCidrs sets DatabasePostgresqlAllowedCidrs field to given value.

### HasDatabasePostgresqlAllowedCidrs

`func (o *ClusterAdvancedSettings) HasDatabasePostgresqlAllowedCidrs() bool`

HasDatabasePostgresqlAllowedCidrs returns a boolean if a field has been set.

### GetDatabaseMysqlDenyAnyAccess

`func (o *ClusterAdvancedSettings) GetDatabaseMysqlDenyAnyAccess() bool`

GetDatabaseMysqlDenyAnyAccess returns the DatabaseMysqlDenyAnyAccess field if non-nil, zero value otherwise.

### GetDatabaseMysqlDenyAnyAccessOk

`func (o *ClusterAdvancedSettings) GetDatabaseMysqlDenyAnyAccessOk() (*bool, bool)`

GetDatabaseMysqlDenyAnyAccessOk returns a tuple with the DatabaseMysqlDenyAnyAccess field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDatabaseMysqlDenyAnyAccess

`func (o *ClusterAdvancedSettings) SetDatabaseMysqlDenyAnyAccess(v bool)`

SetDatabaseMysqlDenyAnyAccess sets DatabaseMysqlDenyAnyAccess field to given value.

### HasDatabaseMysqlDenyAnyAccess

`func (o *ClusterAdvancedSettings) HasDatabaseMysqlDenyAnyAccess() bool`

HasDatabaseMysqlDenyAnyAccess returns a boolean if a field has been set.

### GetDatabaseMysqlAllowedCidrs

`func (o *ClusterAdvancedSettings) GetDatabaseMysqlAllowedCidrs() []string`

GetDatabaseMysqlAllowedCidrs returns the DatabaseMysqlAllowedCidrs field if non-nil, zero value otherwise.

### GetDatabaseMysqlAllowedCidrsOk

`func (o *ClusterAdvancedSettings) GetDatabaseMysqlAllowedCidrsOk() (*[]string, bool)`

GetDatabaseMysqlAllowedCidrsOk returns a tuple with the DatabaseMysqlAllowedCidrs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDatabaseMysqlAllowedCidrs

`func (o *ClusterAdvancedSettings) SetDatabaseMysqlAllowedCidrs(v []string)`

SetDatabaseMysqlAllowedCidrs sets DatabaseMysqlAllowedCidrs field to given value.

### HasDatabaseMysqlAllowedCidrs

`func (o *ClusterAdvancedSettings) HasDatabaseMysqlAllowedCidrs() bool`

HasDatabaseMysqlAllowedCidrs returns a boolean if a field has been set.

### GetDatabaseMongodbDenyAnyAccess

`func (o *ClusterAdvancedSettings) GetDatabaseMongodbDenyAnyAccess() bool`

GetDatabaseMongodbDenyAnyAccess returns the DatabaseMongodbDenyAnyAccess field if non-nil, zero value otherwise.

### GetDatabaseMongodbDenyAnyAccessOk

`func (o *ClusterAdvancedSettings) GetDatabaseMongodbDenyAnyAccessOk() (*bool, bool)`

GetDatabaseMongodbDenyAnyAccessOk returns a tuple with the DatabaseMongodbDenyAnyAccess field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDatabaseMongodbDenyAnyAccess

`func (o *ClusterAdvancedSettings) SetDatabaseMongodbDenyAnyAccess(v bool)`

SetDatabaseMongodbDenyAnyAccess sets DatabaseMongodbDenyAnyAccess field to given value.

### HasDatabaseMongodbDenyAnyAccess

`func (o *ClusterAdvancedSettings) HasDatabaseMongodbDenyAnyAccess() bool`

HasDatabaseMongodbDenyAnyAccess returns a boolean if a field has been set.

### GetDatabaseMongodbAllowedCidrs

`func (o *ClusterAdvancedSettings) GetDatabaseMongodbAllowedCidrs() []string`

GetDatabaseMongodbAllowedCidrs returns the DatabaseMongodbAllowedCidrs field if non-nil, zero value otherwise.

### GetDatabaseMongodbAllowedCidrsOk

`func (o *ClusterAdvancedSettings) GetDatabaseMongodbAllowedCidrsOk() (*[]string, bool)`

GetDatabaseMongodbAllowedCidrsOk returns a tuple with the DatabaseMongodbAllowedCidrs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDatabaseMongodbAllowedCidrs

`func (o *ClusterAdvancedSettings) SetDatabaseMongodbAllowedCidrs(v []string)`

SetDatabaseMongodbAllowedCidrs sets DatabaseMongodbAllowedCidrs field to given value.

### HasDatabaseMongodbAllowedCidrs

`func (o *ClusterAdvancedSettings) HasDatabaseMongodbAllowedCidrs() bool`

HasDatabaseMongodbAllowedCidrs returns a boolean if a field has been set.

### GetDatabaseRedisDenyAnyAccess

`func (o *ClusterAdvancedSettings) GetDatabaseRedisDenyAnyAccess() bool`

GetDatabaseRedisDenyAnyAccess returns the DatabaseRedisDenyAnyAccess field if non-nil, zero value otherwise.

### GetDatabaseRedisDenyAnyAccessOk

`func (o *ClusterAdvancedSettings) GetDatabaseRedisDenyAnyAccessOk() (*bool, bool)`

GetDatabaseRedisDenyAnyAccessOk returns a tuple with the DatabaseRedisDenyAnyAccess field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDatabaseRedisDenyAnyAccess

`func (o *ClusterAdvancedSettings) SetDatabaseRedisDenyAnyAccess(v bool)`

SetDatabaseRedisDenyAnyAccess sets DatabaseRedisDenyAnyAccess field to given value.

### HasDatabaseRedisDenyAnyAccess

`func (o *ClusterAdvancedSettings) HasDatabaseRedisDenyAnyAccess() bool`

HasDatabaseRedisDenyAnyAccess returns a boolean if a field has been set.

### GetDatabaseRedisAllowedCidrs

`func (o *ClusterAdvancedSettings) GetDatabaseRedisAllowedCidrs() []string`

GetDatabaseRedisAllowedCidrs returns the DatabaseRedisAllowedCidrs field if non-nil, zero value otherwise.

### GetDatabaseRedisAllowedCidrsOk

`func (o *ClusterAdvancedSettings) GetDatabaseRedisAllowedCidrsOk() (*[]string, bool)`

GetDatabaseRedisAllowedCidrsOk returns a tuple with the DatabaseRedisAllowedCidrs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDatabaseRedisAllowedCidrs

`func (o *ClusterAdvancedSettings) SetDatabaseRedisAllowedCidrs(v []string)`

SetDatabaseRedisAllowedCidrs sets DatabaseRedisAllowedCidrs field to given value.

### HasDatabaseRedisAllowedCidrs

`func (o *ClusterAdvancedSettings) HasDatabaseRedisAllowedCidrs() bool`

HasDatabaseRedisAllowedCidrs returns a boolean if a field has been set.

### GetAwsIamAdminGroup

`func (o *ClusterAdvancedSettings) GetAwsIamAdminGroup() string`

GetAwsIamAdminGroup returns the AwsIamAdminGroup field if non-nil, zero value otherwise.

### GetAwsIamAdminGroupOk

`func (o *ClusterAdvancedSettings) GetAwsIamAdminGroupOk() (*string, bool)`

GetAwsIamAdminGroupOk returns a tuple with the AwsIamAdminGroup field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsIamAdminGroup

`func (o *ClusterAdvancedSettings) SetAwsIamAdminGroup(v string)`

SetAwsIamAdminGroup sets AwsIamAdminGroup field to given value.

### HasAwsIamAdminGroup

`func (o *ClusterAdvancedSettings) HasAwsIamAdminGroup() bool`

HasAwsIamAdminGroup returns a boolean if a field has been set.

### GetAwsEksEc2MetadataImds

`func (o *ClusterAdvancedSettings) GetAwsEksEc2MetadataImds() string`

GetAwsEksEc2MetadataImds returns the AwsEksEc2MetadataImds field if non-nil, zero value otherwise.

### GetAwsEksEc2MetadataImdsOk

`func (o *ClusterAdvancedSettings) GetAwsEksEc2MetadataImdsOk() (*string, bool)`

GetAwsEksEc2MetadataImdsOk returns a tuple with the AwsEksEc2MetadataImds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsEksEc2MetadataImds

`func (o *ClusterAdvancedSettings) SetAwsEksEc2MetadataImds(v string)`

SetAwsEksEc2MetadataImds sets AwsEksEc2MetadataImds field to given value.

### HasAwsEksEc2MetadataImds

`func (o *ClusterAdvancedSettings) HasAwsEksEc2MetadataImds() bool`

HasAwsEksEc2MetadataImds returns a boolean if a field has been set.

### GetAwsEksEc2MetadataHopLimit

`func (o *ClusterAdvancedSettings) GetAwsEksEc2MetadataHopLimit() int32`

GetAwsEksEc2MetadataHopLimit returns the AwsEksEc2MetadataHopLimit field if non-nil, zero value otherwise.

### GetAwsEksEc2MetadataHopLimitOk

`func (o *ClusterAdvancedSettings) GetAwsEksEc2MetadataHopLimitOk() (*int32, bool)`

GetAwsEksEc2MetadataHopLimitOk returns a tuple with the AwsEksEc2MetadataHopLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsEksEc2MetadataHopLimit

`func (o *ClusterAdvancedSettings) SetAwsEksEc2MetadataHopLimit(v int32)`

SetAwsEksEc2MetadataHopLimit sets AwsEksEc2MetadataHopLimit field to given value.

### HasAwsEksEc2MetadataHopLimit

`func (o *ClusterAdvancedSettings) HasAwsEksEc2MetadataHopLimit() bool`

HasAwsEksEc2MetadataHopLimit returns a boolean if a field has been set.

### GetAwsEksVpcCniEnablePolicyEventLogs

`func (o *ClusterAdvancedSettings) GetAwsEksVpcCniEnablePolicyEventLogs() string`

GetAwsEksVpcCniEnablePolicyEventLogs returns the AwsEksVpcCniEnablePolicyEventLogs field if non-nil, zero value otherwise.

### GetAwsEksVpcCniEnablePolicyEventLogsOk

`func (o *ClusterAdvancedSettings) GetAwsEksVpcCniEnablePolicyEventLogsOk() (*string, bool)`

GetAwsEksVpcCniEnablePolicyEventLogsOk returns a tuple with the AwsEksVpcCniEnablePolicyEventLogs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsEksVpcCniEnablePolicyEventLogs

`func (o *ClusterAdvancedSettings) SetAwsEksVpcCniEnablePolicyEventLogs(v string)`

SetAwsEksVpcCniEnablePolicyEventLogs sets AwsEksVpcCniEnablePolicyEventLogs field to given value.

### HasAwsEksVpcCniEnablePolicyEventLogs

`func (o *ClusterAdvancedSettings) HasAwsEksVpcCniEnablePolicyEventLogs() bool`

HasAwsEksVpcCniEnablePolicyEventLogs returns a boolean if a field has been set.

### GetAwsEksVpcCniNetworkPolicyLogLevel

`func (o *ClusterAdvancedSettings) GetAwsEksVpcCniNetworkPolicyLogLevel() string`

GetAwsEksVpcCniNetworkPolicyLogLevel returns the AwsEksVpcCniNetworkPolicyLogLevel field if non-nil, zero value otherwise.

### GetAwsEksVpcCniNetworkPolicyLogLevelOk

`func (o *ClusterAdvancedSettings) GetAwsEksVpcCniNetworkPolicyLogLevelOk() (*string, bool)`

GetAwsEksVpcCniNetworkPolicyLogLevelOk returns a tuple with the AwsEksVpcCniNetworkPolicyLogLevel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsEksVpcCniNetworkPolicyLogLevel

`func (o *ClusterAdvancedSettings) SetAwsEksVpcCniNetworkPolicyLogLevel(v string)`

SetAwsEksVpcCniNetworkPolicyLogLevel sets AwsEksVpcCniNetworkPolicyLogLevel field to given value.

### HasAwsEksVpcCniNetworkPolicyLogLevel

`func (o *ClusterAdvancedSettings) HasAwsEksVpcCniNetworkPolicyLogLevel() bool`

HasAwsEksVpcCniNetworkPolicyLogLevel returns a boolean if a field has been set.

### GetAwsEksVpcCniEnablePodSecurityGroups

`func (o *ClusterAdvancedSettings) GetAwsEksVpcCniEnablePodSecurityGroups() string`

GetAwsEksVpcCniEnablePodSecurityGroups returns the AwsEksVpcCniEnablePodSecurityGroups field if non-nil, zero value otherwise.

### GetAwsEksVpcCniEnablePodSecurityGroupsOk

`func (o *ClusterAdvancedSettings) GetAwsEksVpcCniEnablePodSecurityGroupsOk() (*string, bool)`

GetAwsEksVpcCniEnablePodSecurityGroupsOk returns a tuple with the AwsEksVpcCniEnablePodSecurityGroups field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsEksVpcCniEnablePodSecurityGroups

`func (o *ClusterAdvancedSettings) SetAwsEksVpcCniEnablePodSecurityGroups(v string)`

SetAwsEksVpcCniEnablePodSecurityGroups sets AwsEksVpcCniEnablePodSecurityGroups field to given value.

### HasAwsEksVpcCniEnablePodSecurityGroups

`func (o *ClusterAdvancedSettings) HasAwsEksVpcCniEnablePodSecurityGroups() bool`

HasAwsEksVpcCniEnablePodSecurityGroups returns a boolean if a field has been set.

### GetAwsEksEc2Ami

`func (o *ClusterAdvancedSettings) GetAwsEksEc2Ami() string`

GetAwsEksEc2Ami returns the AwsEksEc2Ami field if non-nil, zero value otherwise.

### GetAwsEksEc2AmiOk

`func (o *ClusterAdvancedSettings) GetAwsEksEc2AmiOk() (*string, bool)`

GetAwsEksEc2AmiOk returns a tuple with the AwsEksEc2Ami field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsEksEc2Ami

`func (o *ClusterAdvancedSettings) SetAwsEksEc2Ami(v string)`

SetAwsEksEc2Ami sets AwsEksEc2Ami field to given value.

### HasAwsEksEc2Ami

`func (o *ClusterAdvancedSettings) HasAwsEksEc2Ami() bool`

HasAwsEksEc2Ami returns a boolean if a field has been set.

### GetAwsEksKarpenterPrivatePoolCpuManagerPolicyStatic

`func (o *ClusterAdvancedSettings) GetAwsEksKarpenterPrivatePoolCpuManagerPolicyStatic() bool`

GetAwsEksKarpenterPrivatePoolCpuManagerPolicyStatic returns the AwsEksKarpenterPrivatePoolCpuManagerPolicyStatic field if non-nil, zero value otherwise.

### GetAwsEksKarpenterPrivatePoolCpuManagerPolicyStaticOk

`func (o *ClusterAdvancedSettings) GetAwsEksKarpenterPrivatePoolCpuManagerPolicyStaticOk() (*bool, bool)`

GetAwsEksKarpenterPrivatePoolCpuManagerPolicyStaticOk returns a tuple with the AwsEksKarpenterPrivatePoolCpuManagerPolicyStatic field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsEksKarpenterPrivatePoolCpuManagerPolicyStatic

`func (o *ClusterAdvancedSettings) SetAwsEksKarpenterPrivatePoolCpuManagerPolicyStatic(v bool)`

SetAwsEksKarpenterPrivatePoolCpuManagerPolicyStatic sets AwsEksKarpenterPrivatePoolCpuManagerPolicyStatic field to given value.

### HasAwsEksKarpenterPrivatePoolCpuManagerPolicyStatic

`func (o *ClusterAdvancedSettings) HasAwsEksKarpenterPrivatePoolCpuManagerPolicyStatic() bool`

HasAwsEksKarpenterPrivatePoolCpuManagerPolicyStatic returns a boolean if a field has been set.

### GetAwsEksKarpenterPreferencePolicy

`func (o *ClusterAdvancedSettings) GetAwsEksKarpenterPreferencePolicy() string`

GetAwsEksKarpenterPreferencePolicy returns the AwsEksKarpenterPreferencePolicy field if non-nil, zero value otherwise.

### GetAwsEksKarpenterPreferencePolicyOk

`func (o *ClusterAdvancedSettings) GetAwsEksKarpenterPreferencePolicyOk() (*string, bool)`

GetAwsEksKarpenterPreferencePolicyOk returns a tuple with the AwsEksKarpenterPreferencePolicy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsEksKarpenterPreferencePolicy

`func (o *ClusterAdvancedSettings) SetAwsEksKarpenterPreferencePolicy(v string)`

SetAwsEksKarpenterPreferencePolicy sets AwsEksKarpenterPreferencePolicy field to given value.

### HasAwsEksKarpenterPreferencePolicy

`func (o *ClusterAdvancedSettings) HasAwsEksKarpenterPreferencePolicy() bool`

HasAwsEksKarpenterPreferencePolicy returns a boolean if a field has been set.

### GetPlecoResourcesTtl

`func (o *ClusterAdvancedSettings) GetPlecoResourcesTtl() int32`

GetPlecoResourcesTtl returns the PlecoResourcesTtl field if non-nil, zero value otherwise.

### GetPlecoResourcesTtlOk

`func (o *ClusterAdvancedSettings) GetPlecoResourcesTtlOk() (*int32, bool)`

GetPlecoResourcesTtlOk returns a tuple with the PlecoResourcesTtl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlecoResourcesTtl

`func (o *ClusterAdvancedSettings) SetPlecoResourcesTtl(v int32)`

SetPlecoResourcesTtl sets PlecoResourcesTtl field to given value.

### HasPlecoResourcesTtl

`func (o *ClusterAdvancedSettings) HasPlecoResourcesTtl() bool`

HasPlecoResourcesTtl returns a boolean if a field has been set.

### GetRegistryMirroringMode

`func (o *ClusterAdvancedSettings) GetRegistryMirroringMode() RegistryMirroringModeEnum`

GetRegistryMirroringMode returns the RegistryMirroringMode field if non-nil, zero value otherwise.

### GetRegistryMirroringModeOk

`func (o *ClusterAdvancedSettings) GetRegistryMirroringModeOk() (*RegistryMirroringModeEnum, bool)`

GetRegistryMirroringModeOk returns a tuple with the RegistryMirroringMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegistryMirroringMode

`func (o *ClusterAdvancedSettings) SetRegistryMirroringMode(v RegistryMirroringModeEnum)`

SetRegistryMirroringMode sets RegistryMirroringMode field to given value.

### HasRegistryMirroringMode

`func (o *ClusterAdvancedSettings) HasRegistryMirroringMode() bool`

HasRegistryMirroringMode returns a boolean if a field has been set.

### GetNginxVcpuRequestInMilliCpu

`func (o *ClusterAdvancedSettings) GetNginxVcpuRequestInMilliCpu() int32`

GetNginxVcpuRequestInMilliCpu returns the NginxVcpuRequestInMilliCpu field if non-nil, zero value otherwise.

### GetNginxVcpuRequestInMilliCpuOk

`func (o *ClusterAdvancedSettings) GetNginxVcpuRequestInMilliCpuOk() (*int32, bool)`

GetNginxVcpuRequestInMilliCpuOk returns a tuple with the NginxVcpuRequestInMilliCpu field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNginxVcpuRequestInMilliCpu

`func (o *ClusterAdvancedSettings) SetNginxVcpuRequestInMilliCpu(v int32)`

SetNginxVcpuRequestInMilliCpu sets NginxVcpuRequestInMilliCpu field to given value.

### HasNginxVcpuRequestInMilliCpu

`func (o *ClusterAdvancedSettings) HasNginxVcpuRequestInMilliCpu() bool`

HasNginxVcpuRequestInMilliCpu returns a boolean if a field has been set.

### GetNginxVcpuLimitInMilliCpu

`func (o *ClusterAdvancedSettings) GetNginxVcpuLimitInMilliCpu() int32`

GetNginxVcpuLimitInMilliCpu returns the NginxVcpuLimitInMilliCpu field if non-nil, zero value otherwise.

### GetNginxVcpuLimitInMilliCpuOk

`func (o *ClusterAdvancedSettings) GetNginxVcpuLimitInMilliCpuOk() (*int32, bool)`

GetNginxVcpuLimitInMilliCpuOk returns a tuple with the NginxVcpuLimitInMilliCpu field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNginxVcpuLimitInMilliCpu

`func (o *ClusterAdvancedSettings) SetNginxVcpuLimitInMilliCpu(v int32)`

SetNginxVcpuLimitInMilliCpu sets NginxVcpuLimitInMilliCpu field to given value.

### HasNginxVcpuLimitInMilliCpu

`func (o *ClusterAdvancedSettings) HasNginxVcpuLimitInMilliCpu() bool`

HasNginxVcpuLimitInMilliCpu returns a boolean if a field has been set.

### GetNginxMemoryRequestInMib

`func (o *ClusterAdvancedSettings) GetNginxMemoryRequestInMib() int32`

GetNginxMemoryRequestInMib returns the NginxMemoryRequestInMib field if non-nil, zero value otherwise.

### GetNginxMemoryRequestInMibOk

`func (o *ClusterAdvancedSettings) GetNginxMemoryRequestInMibOk() (*int32, bool)`

GetNginxMemoryRequestInMibOk returns a tuple with the NginxMemoryRequestInMib field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNginxMemoryRequestInMib

`func (o *ClusterAdvancedSettings) SetNginxMemoryRequestInMib(v int32)`

SetNginxMemoryRequestInMib sets NginxMemoryRequestInMib field to given value.

### HasNginxMemoryRequestInMib

`func (o *ClusterAdvancedSettings) HasNginxMemoryRequestInMib() bool`

HasNginxMemoryRequestInMib returns a boolean if a field has been set.

### GetNginxMemoryLimitInMib

`func (o *ClusterAdvancedSettings) GetNginxMemoryLimitInMib() int32`

GetNginxMemoryLimitInMib returns the NginxMemoryLimitInMib field if non-nil, zero value otherwise.

### GetNginxMemoryLimitInMibOk

`func (o *ClusterAdvancedSettings) GetNginxMemoryLimitInMibOk() (*int32, bool)`

GetNginxMemoryLimitInMibOk returns a tuple with the NginxMemoryLimitInMib field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNginxMemoryLimitInMib

`func (o *ClusterAdvancedSettings) SetNginxMemoryLimitInMib(v int32)`

SetNginxMemoryLimitInMib sets NginxMemoryLimitInMib field to given value.

### HasNginxMemoryLimitInMib

`func (o *ClusterAdvancedSettings) HasNginxMemoryLimitInMib() bool`

HasNginxMemoryLimitInMib returns a boolean if a field has been set.

### GetEnvoyGatewayApiHttpRequestTimeoutSeconds

`func (o *ClusterAdvancedSettings) GetEnvoyGatewayApiHttpRequestTimeoutSeconds() int32`

GetEnvoyGatewayApiHttpRequestTimeoutSeconds returns the EnvoyGatewayApiHttpRequestTimeoutSeconds field if non-nil, zero value otherwise.

### GetEnvoyGatewayApiHttpRequestTimeoutSecondsOk

`func (o *ClusterAdvancedSettings) GetEnvoyGatewayApiHttpRequestTimeoutSecondsOk() (*int32, bool)`

GetEnvoyGatewayApiHttpRequestTimeoutSecondsOk returns a tuple with the EnvoyGatewayApiHttpRequestTimeoutSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvoyGatewayApiHttpRequestTimeoutSeconds

`func (o *ClusterAdvancedSettings) SetEnvoyGatewayApiHttpRequestTimeoutSeconds(v int32)`

SetEnvoyGatewayApiHttpRequestTimeoutSeconds sets EnvoyGatewayApiHttpRequestTimeoutSeconds field to given value.

### HasEnvoyGatewayApiHttpRequestTimeoutSeconds

`func (o *ClusterAdvancedSettings) HasEnvoyGatewayApiHttpRequestTimeoutSeconds() bool`

HasEnvoyGatewayApiHttpRequestTimeoutSeconds returns a boolean if a field has been set.

### SetEnvoyGatewayApiHttpRequestTimeoutSecondsNil

`func (o *ClusterAdvancedSettings) SetEnvoyGatewayApiHttpRequestTimeoutSecondsNil(b bool)`

 SetEnvoyGatewayApiHttpRequestTimeoutSecondsNil sets the value for EnvoyGatewayApiHttpRequestTimeoutSeconds to be an explicit nil

### UnsetEnvoyGatewayApiHttpRequestTimeoutSeconds
`func (o *ClusterAdvancedSettings) UnsetEnvoyGatewayApiHttpRequestTimeoutSeconds()`

UnsetEnvoyGatewayApiHttpRequestTimeoutSeconds ensures that no value is present for EnvoyGatewayApiHttpRequestTimeoutSeconds, not even an explicit nil
### GetEnvoyGatewayApiHttpConnectionIdleTimeoutSeconds

`func (o *ClusterAdvancedSettings) GetEnvoyGatewayApiHttpConnectionIdleTimeoutSeconds() int32`

GetEnvoyGatewayApiHttpConnectionIdleTimeoutSeconds returns the EnvoyGatewayApiHttpConnectionIdleTimeoutSeconds field if non-nil, zero value otherwise.

### GetEnvoyGatewayApiHttpConnectionIdleTimeoutSecondsOk

`func (o *ClusterAdvancedSettings) GetEnvoyGatewayApiHttpConnectionIdleTimeoutSecondsOk() (*int32, bool)`

GetEnvoyGatewayApiHttpConnectionIdleTimeoutSecondsOk returns a tuple with the EnvoyGatewayApiHttpConnectionIdleTimeoutSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvoyGatewayApiHttpConnectionIdleTimeoutSeconds

`func (o *ClusterAdvancedSettings) SetEnvoyGatewayApiHttpConnectionIdleTimeoutSeconds(v int32)`

SetEnvoyGatewayApiHttpConnectionIdleTimeoutSeconds sets EnvoyGatewayApiHttpConnectionIdleTimeoutSeconds field to given value.

### HasEnvoyGatewayApiHttpConnectionIdleTimeoutSeconds

`func (o *ClusterAdvancedSettings) HasEnvoyGatewayApiHttpConnectionIdleTimeoutSeconds() bool`

HasEnvoyGatewayApiHttpConnectionIdleTimeoutSeconds returns a boolean if a field has been set.

### SetEnvoyGatewayApiHttpConnectionIdleTimeoutSecondsNil

`func (o *ClusterAdvancedSettings) SetEnvoyGatewayApiHttpConnectionIdleTimeoutSecondsNil(b bool)`

 SetEnvoyGatewayApiHttpConnectionIdleTimeoutSecondsNil sets the value for EnvoyGatewayApiHttpConnectionIdleTimeoutSeconds to be an explicit nil

### UnsetEnvoyGatewayApiHttpConnectionIdleTimeoutSeconds
`func (o *ClusterAdvancedSettings) UnsetEnvoyGatewayApiHttpConnectionIdleTimeoutSeconds()`

UnsetEnvoyGatewayApiHttpConnectionIdleTimeoutSeconds ensures that no value is present for EnvoyGatewayApiHttpConnectionIdleTimeoutSeconds, not even an explicit nil
### GetEnvoyGatewayApiRetryNumRetries

`func (o *ClusterAdvancedSettings) GetEnvoyGatewayApiRetryNumRetries() int32`

GetEnvoyGatewayApiRetryNumRetries returns the EnvoyGatewayApiRetryNumRetries field if non-nil, zero value otherwise.

### GetEnvoyGatewayApiRetryNumRetriesOk

`func (o *ClusterAdvancedSettings) GetEnvoyGatewayApiRetryNumRetriesOk() (*int32, bool)`

GetEnvoyGatewayApiRetryNumRetriesOk returns a tuple with the EnvoyGatewayApiRetryNumRetries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvoyGatewayApiRetryNumRetries

`func (o *ClusterAdvancedSettings) SetEnvoyGatewayApiRetryNumRetries(v int32)`

SetEnvoyGatewayApiRetryNumRetries sets EnvoyGatewayApiRetryNumRetries field to given value.

### HasEnvoyGatewayApiRetryNumRetries

`func (o *ClusterAdvancedSettings) HasEnvoyGatewayApiRetryNumRetries() bool`

HasEnvoyGatewayApiRetryNumRetries returns a boolean if a field has been set.

### SetEnvoyGatewayApiRetryNumRetriesNil

`func (o *ClusterAdvancedSettings) SetEnvoyGatewayApiRetryNumRetriesNil(b bool)`

 SetEnvoyGatewayApiRetryNumRetriesNil sets the value for EnvoyGatewayApiRetryNumRetries to be an explicit nil

### UnsetEnvoyGatewayApiRetryNumRetries
`func (o *ClusterAdvancedSettings) UnsetEnvoyGatewayApiRetryNumRetries()`

UnsetEnvoyGatewayApiRetryNumRetries ensures that no value is present for EnvoyGatewayApiRetryNumRetries, not even an explicit nil
### GetEnvoyGatewayApiRetryRetryOn

`func (o *ClusterAdvancedSettings) GetEnvoyGatewayApiRetryRetryOn() string`

GetEnvoyGatewayApiRetryRetryOn returns the EnvoyGatewayApiRetryRetryOn field if non-nil, zero value otherwise.

### GetEnvoyGatewayApiRetryRetryOnOk

`func (o *ClusterAdvancedSettings) GetEnvoyGatewayApiRetryRetryOnOk() (*string, bool)`

GetEnvoyGatewayApiRetryRetryOnOk returns a tuple with the EnvoyGatewayApiRetryRetryOn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvoyGatewayApiRetryRetryOn

`func (o *ClusterAdvancedSettings) SetEnvoyGatewayApiRetryRetryOn(v string)`

SetEnvoyGatewayApiRetryRetryOn sets EnvoyGatewayApiRetryRetryOn field to given value.

### HasEnvoyGatewayApiRetryRetryOn

`func (o *ClusterAdvancedSettings) HasEnvoyGatewayApiRetryRetryOn() bool`

HasEnvoyGatewayApiRetryRetryOn returns a boolean if a field has been set.

### SetEnvoyGatewayApiRetryRetryOnNil

`func (o *ClusterAdvancedSettings) SetEnvoyGatewayApiRetryRetryOnNil(b bool)`

 SetEnvoyGatewayApiRetryRetryOnNil sets the value for EnvoyGatewayApiRetryRetryOn to be an explicit nil

### UnsetEnvoyGatewayApiRetryRetryOn
`func (o *ClusterAdvancedSettings) UnsetEnvoyGatewayApiRetryRetryOn()`

UnsetEnvoyGatewayApiRetryRetryOn ensures that no value is present for EnvoyGatewayApiRetryRetryOn, not even an explicit nil
### GetEnvoyGatewayApiRetryHttpStatusCodes

`func (o *ClusterAdvancedSettings) GetEnvoyGatewayApiRetryHttpStatusCodes() string`

GetEnvoyGatewayApiRetryHttpStatusCodes returns the EnvoyGatewayApiRetryHttpStatusCodes field if non-nil, zero value otherwise.

### GetEnvoyGatewayApiRetryHttpStatusCodesOk

`func (o *ClusterAdvancedSettings) GetEnvoyGatewayApiRetryHttpStatusCodesOk() (*string, bool)`

GetEnvoyGatewayApiRetryHttpStatusCodesOk returns a tuple with the EnvoyGatewayApiRetryHttpStatusCodes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvoyGatewayApiRetryHttpStatusCodes

`func (o *ClusterAdvancedSettings) SetEnvoyGatewayApiRetryHttpStatusCodes(v string)`

SetEnvoyGatewayApiRetryHttpStatusCodes sets EnvoyGatewayApiRetryHttpStatusCodes field to given value.

### HasEnvoyGatewayApiRetryHttpStatusCodes

`func (o *ClusterAdvancedSettings) HasEnvoyGatewayApiRetryHttpStatusCodes() bool`

HasEnvoyGatewayApiRetryHttpStatusCodes returns a boolean if a field has been set.

### SetEnvoyGatewayApiRetryHttpStatusCodesNil

`func (o *ClusterAdvancedSettings) SetEnvoyGatewayApiRetryHttpStatusCodesNil(b bool)`

 SetEnvoyGatewayApiRetryHttpStatusCodesNil sets the value for EnvoyGatewayApiRetryHttpStatusCodes to be an explicit nil

### UnsetEnvoyGatewayApiRetryHttpStatusCodes
`func (o *ClusterAdvancedSettings) UnsetEnvoyGatewayApiRetryHttpStatusCodes()`

UnsetEnvoyGatewayApiRetryHttpStatusCodes ensures that no value is present for EnvoyGatewayApiRetryHttpStatusCodes, not even an explicit nil
### GetEnvoyGatewayApiRetryPerTryTimeoutSeconds

`func (o *ClusterAdvancedSettings) GetEnvoyGatewayApiRetryPerTryTimeoutSeconds() int32`

GetEnvoyGatewayApiRetryPerTryTimeoutSeconds returns the EnvoyGatewayApiRetryPerTryTimeoutSeconds field if non-nil, zero value otherwise.

### GetEnvoyGatewayApiRetryPerTryTimeoutSecondsOk

`func (o *ClusterAdvancedSettings) GetEnvoyGatewayApiRetryPerTryTimeoutSecondsOk() (*int32, bool)`

GetEnvoyGatewayApiRetryPerTryTimeoutSecondsOk returns a tuple with the EnvoyGatewayApiRetryPerTryTimeoutSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvoyGatewayApiRetryPerTryTimeoutSeconds

`func (o *ClusterAdvancedSettings) SetEnvoyGatewayApiRetryPerTryTimeoutSeconds(v int32)`

SetEnvoyGatewayApiRetryPerTryTimeoutSeconds sets EnvoyGatewayApiRetryPerTryTimeoutSeconds field to given value.

### HasEnvoyGatewayApiRetryPerTryTimeoutSeconds

`func (o *ClusterAdvancedSettings) HasEnvoyGatewayApiRetryPerTryTimeoutSeconds() bool`

HasEnvoyGatewayApiRetryPerTryTimeoutSeconds returns a boolean if a field has been set.

### SetEnvoyGatewayApiRetryPerTryTimeoutSecondsNil

`func (o *ClusterAdvancedSettings) SetEnvoyGatewayApiRetryPerTryTimeoutSecondsNil(b bool)`

 SetEnvoyGatewayApiRetryPerTryTimeoutSecondsNil sets the value for EnvoyGatewayApiRetryPerTryTimeoutSeconds to be an explicit nil

### UnsetEnvoyGatewayApiRetryPerTryTimeoutSeconds
`func (o *ClusterAdvancedSettings) UnsetEnvoyGatewayApiRetryPerTryTimeoutSeconds()`

UnsetEnvoyGatewayApiRetryPerTryTimeoutSeconds ensures that no value is present for EnvoyGatewayApiRetryPerTryTimeoutSeconds, not even an explicit nil
### GetEnvoyGatewayApiHttpMaxRequestHeadersCount

`func (o *ClusterAdvancedSettings) GetEnvoyGatewayApiHttpMaxRequestHeadersCount() int32`

GetEnvoyGatewayApiHttpMaxRequestHeadersCount returns the EnvoyGatewayApiHttpMaxRequestHeadersCount field if non-nil, zero value otherwise.

### GetEnvoyGatewayApiHttpMaxRequestHeadersCountOk

`func (o *ClusterAdvancedSettings) GetEnvoyGatewayApiHttpMaxRequestHeadersCountOk() (*int32, bool)`

GetEnvoyGatewayApiHttpMaxRequestHeadersCountOk returns a tuple with the EnvoyGatewayApiHttpMaxRequestHeadersCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvoyGatewayApiHttpMaxRequestHeadersCount

`func (o *ClusterAdvancedSettings) SetEnvoyGatewayApiHttpMaxRequestHeadersCount(v int32)`

SetEnvoyGatewayApiHttpMaxRequestHeadersCount sets EnvoyGatewayApiHttpMaxRequestHeadersCount field to given value.

### HasEnvoyGatewayApiHttpMaxRequestHeadersCount

`func (o *ClusterAdvancedSettings) HasEnvoyGatewayApiHttpMaxRequestHeadersCount() bool`

HasEnvoyGatewayApiHttpMaxRequestHeadersCount returns a boolean if a field has been set.

### SetEnvoyGatewayApiHttpMaxRequestHeadersCountNil

`func (o *ClusterAdvancedSettings) SetEnvoyGatewayApiHttpMaxRequestHeadersCountNil(b bool)`

 SetEnvoyGatewayApiHttpMaxRequestHeadersCountNil sets the value for EnvoyGatewayApiHttpMaxRequestHeadersCount to be an explicit nil

### UnsetEnvoyGatewayApiHttpMaxRequestHeadersCount
`func (o *ClusterAdvancedSettings) UnsetEnvoyGatewayApiHttpMaxRequestHeadersCount()`

UnsetEnvoyGatewayApiHttpMaxRequestHeadersCount ensures that no value is present for EnvoyGatewayApiHttpMaxRequestHeadersCount, not even an explicit nil
### GetEnvoyEnablePostQuantumKeyExchange

`func (o *ClusterAdvancedSettings) GetEnvoyEnablePostQuantumKeyExchange() bool`

GetEnvoyEnablePostQuantumKeyExchange returns the EnvoyEnablePostQuantumKeyExchange field if non-nil, zero value otherwise.

### GetEnvoyEnablePostQuantumKeyExchangeOk

`func (o *ClusterAdvancedSettings) GetEnvoyEnablePostQuantumKeyExchangeOk() (*bool, bool)`

GetEnvoyEnablePostQuantumKeyExchangeOk returns a tuple with the EnvoyEnablePostQuantumKeyExchange field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvoyEnablePostQuantumKeyExchange

`func (o *ClusterAdvancedSettings) SetEnvoyEnablePostQuantumKeyExchange(v bool)`

SetEnvoyEnablePostQuantumKeyExchange sets EnvoyEnablePostQuantumKeyExchange field to given value.

### HasEnvoyEnablePostQuantumKeyExchange

`func (o *ClusterAdvancedSettings) HasEnvoyEnablePostQuantumKeyExchange() bool`

HasEnvoyEnablePostQuantumKeyExchange returns a boolean if a field has been set.

### GetEnvoyProxyVcpuRequestInMilliCpu

`func (o *ClusterAdvancedSettings) GetEnvoyProxyVcpuRequestInMilliCpu() int32`

GetEnvoyProxyVcpuRequestInMilliCpu returns the EnvoyProxyVcpuRequestInMilliCpu field if non-nil, zero value otherwise.

### GetEnvoyProxyVcpuRequestInMilliCpuOk

`func (o *ClusterAdvancedSettings) GetEnvoyProxyVcpuRequestInMilliCpuOk() (*int32, bool)`

GetEnvoyProxyVcpuRequestInMilliCpuOk returns a tuple with the EnvoyProxyVcpuRequestInMilliCpu field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvoyProxyVcpuRequestInMilliCpu

`func (o *ClusterAdvancedSettings) SetEnvoyProxyVcpuRequestInMilliCpu(v int32)`

SetEnvoyProxyVcpuRequestInMilliCpu sets EnvoyProxyVcpuRequestInMilliCpu field to given value.

### HasEnvoyProxyVcpuRequestInMilliCpu

`func (o *ClusterAdvancedSettings) HasEnvoyProxyVcpuRequestInMilliCpu() bool`

HasEnvoyProxyVcpuRequestInMilliCpu returns a boolean if a field has been set.

### SetEnvoyProxyVcpuRequestInMilliCpuNil

`func (o *ClusterAdvancedSettings) SetEnvoyProxyVcpuRequestInMilliCpuNil(b bool)`

 SetEnvoyProxyVcpuRequestInMilliCpuNil sets the value for EnvoyProxyVcpuRequestInMilliCpu to be an explicit nil

### UnsetEnvoyProxyVcpuRequestInMilliCpu
`func (o *ClusterAdvancedSettings) UnsetEnvoyProxyVcpuRequestInMilliCpu()`

UnsetEnvoyProxyVcpuRequestInMilliCpu ensures that no value is present for EnvoyProxyVcpuRequestInMilliCpu, not even an explicit nil
### GetEnvoyProxyMemoryRequestInMib

`func (o *ClusterAdvancedSettings) GetEnvoyProxyMemoryRequestInMib() int32`

GetEnvoyProxyMemoryRequestInMib returns the EnvoyProxyMemoryRequestInMib field if non-nil, zero value otherwise.

### GetEnvoyProxyMemoryRequestInMibOk

`func (o *ClusterAdvancedSettings) GetEnvoyProxyMemoryRequestInMibOk() (*int32, bool)`

GetEnvoyProxyMemoryRequestInMibOk returns a tuple with the EnvoyProxyMemoryRequestInMib field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvoyProxyMemoryRequestInMib

`func (o *ClusterAdvancedSettings) SetEnvoyProxyMemoryRequestInMib(v int32)`

SetEnvoyProxyMemoryRequestInMib sets EnvoyProxyMemoryRequestInMib field to given value.

### HasEnvoyProxyMemoryRequestInMib

`func (o *ClusterAdvancedSettings) HasEnvoyProxyMemoryRequestInMib() bool`

HasEnvoyProxyMemoryRequestInMib returns a boolean if a field has been set.

### SetEnvoyProxyMemoryRequestInMibNil

`func (o *ClusterAdvancedSettings) SetEnvoyProxyMemoryRequestInMibNil(b bool)`

 SetEnvoyProxyMemoryRequestInMibNil sets the value for EnvoyProxyMemoryRequestInMib to be an explicit nil

### UnsetEnvoyProxyMemoryRequestInMib
`func (o *ClusterAdvancedSettings) UnsetEnvoyProxyMemoryRequestInMib()`

UnsetEnvoyProxyMemoryRequestInMib ensures that no value is present for EnvoyProxyMemoryRequestInMib, not even an explicit nil
### GetEnvoyProxyMemoryLimitInMib

`func (o *ClusterAdvancedSettings) GetEnvoyProxyMemoryLimitInMib() int32`

GetEnvoyProxyMemoryLimitInMib returns the EnvoyProxyMemoryLimitInMib field if non-nil, zero value otherwise.

### GetEnvoyProxyMemoryLimitInMibOk

`func (o *ClusterAdvancedSettings) GetEnvoyProxyMemoryLimitInMibOk() (*int32, bool)`

GetEnvoyProxyMemoryLimitInMibOk returns a tuple with the EnvoyProxyMemoryLimitInMib field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvoyProxyMemoryLimitInMib

`func (o *ClusterAdvancedSettings) SetEnvoyProxyMemoryLimitInMib(v int32)`

SetEnvoyProxyMemoryLimitInMib sets EnvoyProxyMemoryLimitInMib field to given value.

### HasEnvoyProxyMemoryLimitInMib

`func (o *ClusterAdvancedSettings) HasEnvoyProxyMemoryLimitInMib() bool`

HasEnvoyProxyMemoryLimitInMib returns a boolean if a field has been set.

### SetEnvoyProxyMemoryLimitInMibNil

`func (o *ClusterAdvancedSettings) SetEnvoyProxyMemoryLimitInMibNil(b bool)`

 SetEnvoyProxyMemoryLimitInMibNil sets the value for EnvoyProxyMemoryLimitInMib to be an explicit nil

### UnsetEnvoyProxyMemoryLimitInMib
`func (o *ClusterAdvancedSettings) UnsetEnvoyProxyMemoryLimitInMib()`

UnsetEnvoyProxyMemoryLimitInMib ensures that no value is present for EnvoyProxyMemoryLimitInMib, not even an explicit nil
### GetNginxHpaCpuUtilizationPercentageThreshold

`func (o *ClusterAdvancedSettings) GetNginxHpaCpuUtilizationPercentageThreshold() int32`

GetNginxHpaCpuUtilizationPercentageThreshold returns the NginxHpaCpuUtilizationPercentageThreshold field if non-nil, zero value otherwise.

### GetNginxHpaCpuUtilizationPercentageThresholdOk

`func (o *ClusterAdvancedSettings) GetNginxHpaCpuUtilizationPercentageThresholdOk() (*int32, bool)`

GetNginxHpaCpuUtilizationPercentageThresholdOk returns a tuple with the NginxHpaCpuUtilizationPercentageThreshold field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNginxHpaCpuUtilizationPercentageThreshold

`func (o *ClusterAdvancedSettings) SetNginxHpaCpuUtilizationPercentageThreshold(v int32)`

SetNginxHpaCpuUtilizationPercentageThreshold sets NginxHpaCpuUtilizationPercentageThreshold field to given value.

### HasNginxHpaCpuUtilizationPercentageThreshold

`func (o *ClusterAdvancedSettings) HasNginxHpaCpuUtilizationPercentageThreshold() bool`

HasNginxHpaCpuUtilizationPercentageThreshold returns a boolean if a field has been set.

### GetNginxHpaMinNumberInstances

`func (o *ClusterAdvancedSettings) GetNginxHpaMinNumberInstances() int32`

GetNginxHpaMinNumberInstances returns the NginxHpaMinNumberInstances field if non-nil, zero value otherwise.

### GetNginxHpaMinNumberInstancesOk

`func (o *ClusterAdvancedSettings) GetNginxHpaMinNumberInstancesOk() (*int32, bool)`

GetNginxHpaMinNumberInstancesOk returns a tuple with the NginxHpaMinNumberInstances field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNginxHpaMinNumberInstances

`func (o *ClusterAdvancedSettings) SetNginxHpaMinNumberInstances(v int32)`

SetNginxHpaMinNumberInstances sets NginxHpaMinNumberInstances field to given value.

### HasNginxHpaMinNumberInstances

`func (o *ClusterAdvancedSettings) HasNginxHpaMinNumberInstances() bool`

HasNginxHpaMinNumberInstances returns a boolean if a field has been set.

### GetNginxHpaMaxNumberInstances

`func (o *ClusterAdvancedSettings) GetNginxHpaMaxNumberInstances() int32`

GetNginxHpaMaxNumberInstances returns the NginxHpaMaxNumberInstances field if non-nil, zero value otherwise.

### GetNginxHpaMaxNumberInstancesOk

`func (o *ClusterAdvancedSettings) GetNginxHpaMaxNumberInstancesOk() (*int32, bool)`

GetNginxHpaMaxNumberInstancesOk returns a tuple with the NginxHpaMaxNumberInstances field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNginxHpaMaxNumberInstances

`func (o *ClusterAdvancedSettings) SetNginxHpaMaxNumberInstances(v int32)`

SetNginxHpaMaxNumberInstances sets NginxHpaMaxNumberInstances field to given value.

### HasNginxHpaMaxNumberInstances

`func (o *ClusterAdvancedSettings) HasNginxHpaMaxNumberInstances() bool`

HasNginxHpaMaxNumberInstances returns a boolean if a field has been set.

### GetStorageclassFastSsd

`func (o *ClusterAdvancedSettings) GetStorageclassFastSsd() string`

GetStorageclassFastSsd returns the StorageclassFastSsd field if non-nil, zero value otherwise.

### GetStorageclassFastSsdOk

`func (o *ClusterAdvancedSettings) GetStorageclassFastSsdOk() (*string, bool)`

GetStorageclassFastSsdOk returns a tuple with the StorageclassFastSsd field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStorageclassFastSsd

`func (o *ClusterAdvancedSettings) SetStorageclassFastSsd(v string)`

SetStorageclassFastSsd sets StorageclassFastSsd field to given value.

### HasStorageclassFastSsd

`func (o *ClusterAdvancedSettings) HasStorageclassFastSsd() bool`

HasStorageclassFastSsd returns a boolean if a field has been set.

### GetQoveryStaticIpMode

`func (o *ClusterAdvancedSettings) GetQoveryStaticIpMode() bool`

GetQoveryStaticIpMode returns the QoveryStaticIpMode field if non-nil, zero value otherwise.

### GetQoveryStaticIpModeOk

`func (o *ClusterAdvancedSettings) GetQoveryStaticIpModeOk() (*bool, bool)`

GetQoveryStaticIpModeOk returns a tuple with the QoveryStaticIpMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQoveryStaticIpMode

`func (o *ClusterAdvancedSettings) SetQoveryStaticIpMode(v bool)`

SetQoveryStaticIpMode sets QoveryStaticIpMode field to given value.

### HasQoveryStaticIpMode

`func (o *ClusterAdvancedSettings) HasQoveryStaticIpMode() bool`

HasQoveryStaticIpMode returns a boolean if a field has been set.

### GetK8sApiAllowedPublicAccessCidrs

`func (o *ClusterAdvancedSettings) GetK8sApiAllowedPublicAccessCidrs() []string`

GetK8sApiAllowedPublicAccessCidrs returns the K8sApiAllowedPublicAccessCidrs field if non-nil, zero value otherwise.

### GetK8sApiAllowedPublicAccessCidrsOk

`func (o *ClusterAdvancedSettings) GetK8sApiAllowedPublicAccessCidrsOk() (*[]string, bool)`

GetK8sApiAllowedPublicAccessCidrsOk returns a tuple with the K8sApiAllowedPublicAccessCidrs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetK8sApiAllowedPublicAccessCidrs

`func (o *ClusterAdvancedSettings) SetK8sApiAllowedPublicAccessCidrs(v []string)`

SetK8sApiAllowedPublicAccessCidrs sets K8sApiAllowedPublicAccessCidrs field to given value.

### HasK8sApiAllowedPublicAccessCidrs

`func (o *ClusterAdvancedSettings) HasK8sApiAllowedPublicAccessCidrs() bool`

HasK8sApiAllowedPublicAccessCidrs returns a boolean if a field has been set.

### GetK8sApiPodAccessEnabled

`func (o *ClusterAdvancedSettings) GetK8sApiPodAccessEnabled() bool`

GetK8sApiPodAccessEnabled returns the K8sApiPodAccessEnabled field if non-nil, zero value otherwise.

### GetK8sApiPodAccessEnabledOk

`func (o *ClusterAdvancedSettings) GetK8sApiPodAccessEnabledOk() (*bool, bool)`

GetK8sApiPodAccessEnabledOk returns a tuple with the K8sApiPodAccessEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetK8sApiPodAccessEnabled

`func (o *ClusterAdvancedSettings) SetK8sApiPodAccessEnabled(v bool)`

SetK8sApiPodAccessEnabled sets K8sApiPodAccessEnabled field to given value.

### HasK8sApiPodAccessEnabled

`func (o *ClusterAdvancedSettings) HasK8sApiPodAccessEnabled() bool`

HasK8sApiPodAccessEnabled returns a boolean if a field has been set.

### GetNetworkIsolationNewEnvironmentsIsolated

`func (o *ClusterAdvancedSettings) GetNetworkIsolationNewEnvironmentsIsolated() bool`

GetNetworkIsolationNewEnvironmentsIsolated returns the NetworkIsolationNewEnvironmentsIsolated field if non-nil, zero value otherwise.

### GetNetworkIsolationNewEnvironmentsIsolatedOk

`func (o *ClusterAdvancedSettings) GetNetworkIsolationNewEnvironmentsIsolatedOk() (*bool, bool)`

GetNetworkIsolationNewEnvironmentsIsolatedOk returns a tuple with the NetworkIsolationNewEnvironmentsIsolated field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIsolationNewEnvironmentsIsolated

`func (o *ClusterAdvancedSettings) SetNetworkIsolationNewEnvironmentsIsolated(v bool)`

SetNetworkIsolationNewEnvironmentsIsolated sets NetworkIsolationNewEnvironmentsIsolated field to given value.

### HasNetworkIsolationNewEnvironmentsIsolated

`func (o *ClusterAdvancedSettings) HasNetworkIsolationNewEnvironmentsIsolated() bool`

HasNetworkIsolationNewEnvironmentsIsolated returns a boolean if a field has been set.

### GetNetworkIsolationDisableAllPolicies

`func (o *ClusterAdvancedSettings) GetNetworkIsolationDisableAllPolicies() bool`

GetNetworkIsolationDisableAllPolicies returns the NetworkIsolationDisableAllPolicies field if non-nil, zero value otherwise.

### GetNetworkIsolationDisableAllPoliciesOk

`func (o *ClusterAdvancedSettings) GetNetworkIsolationDisableAllPoliciesOk() (*bool, bool)`

GetNetworkIsolationDisableAllPoliciesOk returns a tuple with the NetworkIsolationDisableAllPolicies field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIsolationDisableAllPolicies

`func (o *ClusterAdvancedSettings) SetNetworkIsolationDisableAllPolicies(v bool)`

SetNetworkIsolationDisableAllPolicies sets NetworkIsolationDisableAllPolicies field to given value.

### HasNetworkIsolationDisableAllPolicies

`func (o *ClusterAdvancedSettings) HasNetworkIsolationDisableAllPolicies() bool`

HasNetworkIsolationDisableAllPolicies returns a boolean if a field has been set.

### GetNetworkIsolationAllowedNamespaces

`func (o *ClusterAdvancedSettings) GetNetworkIsolationAllowedNamespaces() []string`

GetNetworkIsolationAllowedNamespaces returns the NetworkIsolationAllowedNamespaces field if non-nil, zero value otherwise.

### GetNetworkIsolationAllowedNamespacesOk

`func (o *ClusterAdvancedSettings) GetNetworkIsolationAllowedNamespacesOk() (*[]string, bool)`

GetNetworkIsolationAllowedNamespacesOk returns a tuple with the NetworkIsolationAllowedNamespaces field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIsolationAllowedNamespaces

`func (o *ClusterAdvancedSettings) SetNetworkIsolationAllowedNamespaces(v []string)`

SetNetworkIsolationAllowedNamespaces sets NetworkIsolationAllowedNamespaces field to given value.

### HasNetworkIsolationAllowedNamespaces

`func (o *ClusterAdvancedSettings) HasNetworkIsolationAllowedNamespaces() bool`

HasNetworkIsolationAllowedNamespaces returns a boolean if a field has been set.

### GetNetworkIsolationAllowedCidrs

`func (o *ClusterAdvancedSettings) GetNetworkIsolationAllowedCidrs() []string`

GetNetworkIsolationAllowedCidrs returns the NetworkIsolationAllowedCidrs field if non-nil, zero value otherwise.

### GetNetworkIsolationAllowedCidrsOk

`func (o *ClusterAdvancedSettings) GetNetworkIsolationAllowedCidrsOk() (*[]string, bool)`

GetNetworkIsolationAllowedCidrsOk returns a tuple with the NetworkIsolationAllowedCidrs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIsolationAllowedCidrs

`func (o *ClusterAdvancedSettings) SetNetworkIsolationAllowedCidrs(v []string)`

SetNetworkIsolationAllowedCidrs sets NetworkIsolationAllowedCidrs field to given value.

### HasNetworkIsolationAllowedCidrs

`func (o *ClusterAdvancedSettings) HasNetworkIsolationAllowedCidrs() bool`

HasNetworkIsolationAllowedCidrs returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


