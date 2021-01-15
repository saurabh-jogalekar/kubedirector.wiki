This page documents the v1beta1 KubeDirectorConfig data structure.

KubeDirectorConfig is a representation of an administrative configuration set for KubeDirector. Currently only a global configuration (affecting all KubeDirector-managed virtual clusters) is supported; that KubeDirectorConfig resource must be named "kd-global-config" and placed in the same namespace as the KubeDirector deployment.

## KubeDirectorConfigSpec

| Field                                  | Description   |
| -------------------------------------- | ------------- |
| **defaultStorageClassName**<br/>string | Name of the storage class to use for a role that requests persistent storage but does not specify a storage class, instead of using the K8s default storage class. Optional. |
| **defaultServiceType**<br/>string      | Name of the service type to use for a virtual cluster that does not specify a service type. May be "ClusterIP", "NodePort", or "LoadBalancer". Optional: defaults to "LoadBalancer". |
| **nativeSystemdSupport**<br/>boolean   | Whether the K8s platform natively supports systemd inside virtual cluster members, without additional action required from KubeDirector. This should be set true if K8s is running in a RHEL or CentOS environment (OS version 7.2 or later), but should usually be false for K8s in a typical "cloud" environment. Optional: defaults to false. |
| **requiredSecretPrefix**<br/>string    | A prefix that must match against a secret's name before a KubeDirectorCluster can mount that secret. Optional: if unspecified, no such check is performed. |
| **clusterSvcDomainBase**<br/>string    | The domain suffix (including the initial dot character) that is used for composing DNS names in this K8s installation. Used when informing config package scripts about member FQDNs. Optional: if unspecified, defaults to ".svc.cluster.local". |

### KubeDirectorConfigStatus
| Field                                         | Description   |
| --------------------------------------------- | ------------- |
| **state**<br/>string                          | Overall state of the config. May be "creating" or "ready". |
| **generationUID**<br/>string                  | A UID that changes each time the status object changes. Used internally by KubeDirector. |

## KubeDirectorConfig
| Field                                                                | Description   |
| -------------------------------------------------------------------- | ------------- |
| **apiVersion**<br/>string                                            | Must be "kubedirector.hpe.com/v1beta1". |
| **kind**<br/>string                                                  | Must be "KubeDirectorConfig". |
| **metadata**<br/>[ObjectMeta](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.15/#objectmeta-v1-meta) | The metadata.name property must have the value "kd-global-config". |
| **spec**<br/>[KubeDirectorConfigSpec](#kubedirectorconfigspec)       | |
| **status**<br/>[KubeDirectorConfigStatus](#kubedirectorconfigstatus) | Read-only. Do not specify status when creating or updating the resource. Can be read directly as a "status" sub-resource of the KubeDirectorConfig resource. |
