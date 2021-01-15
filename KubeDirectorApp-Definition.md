This page documents the v1beta1 KubeDirectorApp data structure.

KubeDirectorApp is a definition of an application type, which can then be instantiated into virtual clusters using [[KubeDirectorCluster|KubeDirectorCluster-Definition]].

Once a KubeDirectorApp resource is created, it can be freely modified or deleted unless a current KubeDirectorCluster resource refers to it. While such a reference exists the KubeDirectorApp resource is immutable.

## Miscellaneous Components

These fundamental types are the building blocks of the major elements below.

### Endpoint
| Field                       | Description   |
| --------------------------- | ------------- |
| **port**<br/>integer        | The port number where a service can be accessed. |
| **urlScheme**<br/>string    | A well-known description of the protocol used to access the service. For user/client-informational purposes only. Optional. Examples: "https", "spark" |
| **path**<br/>string         | A path used to access http/https (or similar) service endpoints, if the service is not at the "root" exposed at its port. For user/client-informational purposes only. Optional. |
| **isDashboard**<br/>boolean | Whether the service port+path is intended to be viewed in a web browser. For user/client-informational purposes only. Optional: defaults to false. |
| | **properties supported by KD v0.5.0+ below** |
| **hasAuthToken**<br/>boolean | Whether to generate a UUID for any member exposing this service, for use in simple authentication to this service. See the description of the authToken property in the KD cluster per-member status, for more info about how the generated token is advertised. Optional: defaults to false. |

### Label
| Field                      | Description   |
| -------------------------- | ------------- |
| **name**<br/>string        | Short name. Must be non-empty. |
| **description**<br/>string | Long descriptive phrase. Optional. |

### ConfigPackage
| Field                     | Description   |
| ------------------------- | ------------- |
| **packageURL**<br/>string | An app setup package to be downloaded from an http(s) service that is accessible to the k8s container network, or taken from a filepath in the container image's filesystem. Pattern: `^(file\|https?)://.+\.tgz$` |

## Role, Service, and Role/Service Association

These types define the services that the app can provide, and how those services can be deployed in different groupings among the members of a virtual cluster. They are brought together in an app configuration.

### Role
| Field                                 | Description   |
| ------------------------------------- | ------------- |
| **id**<br/>string                     | Identifier unique among roles within this app definition. Must be non-empty. Pattern: `^(([A-Za-z0-9][-A-Za-z0-9_.]*)?[A-Za-z0-9])?$` |
| **cardinality**<br/>string            | Describes the allowed number of role members. If specified as an integer, that number is both min and max. If specified as an integer with the `+` symbol appended, that number is the min (with no max). Examples: "1", "0+", "2+" |
| **imageRepoTag**<br/>string           | The Docker image to be used for role members. Optional: can be left unspecified if the app resource specifies a defaultImageRepoTag. Examples: "my_dockerhub_repo/my_imagename:my_tag" or "quay.io/my_quay_repo/my_imagename:my_tag" |
| **configPackage**<br/>null or [ConfigPackage](#configpackage) | The app setup package to be used for role members (null indicates "no package"). Optional: if unspecified, the app resource's defaultConfigPackage value will be used. |
| **persistDirs**<br/>string array      | The list of filesystem directories to be placed on persistent shared storage for role members (if requested). See defaultPersistDirs for more discussion. Optional: can be left unspecified if the app resource specifies a defaultPersistDirs. Pattern per element: `^/.*[^/]$` |
| **minResources**<br/>resources object | Any required resource amounts for this role, in the same form used to specify limits or requests in [ResourceRequirements](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.15/#resourcerequirements-v1-core). If a minimum value for a kind of resource is specified here, then a KubeDirectorCluster instantiating a virtual cluster for this app must request at least that amount in its relevant role spec. |
| | **properties supported by KD v0.5.0+ below** |
| **eventList**<br/>string array        | Specify which KubeDirectorCluster lifecycle events will cause the app setup package's script to be invoked, for members in this role. See defaultEventList for more discussion. May be "configure", "addnodes", or "delnodes", with the possibility of other event types in future releases. Optional: can be left unspecified if the app resource specifies a defaultEventList. |

### Service
| Field                                  | Description   |
| -------------------------------------- | ------------- |
| **id**<br/>string                      | Identifier unique among services within this app definition. Must be non-empty and less than 16 characters long. Pattern: `^[a-z0-9]([-a-z0-9]*[a-z0-9])?$` |
| **label**<br/>[Label](#label)          | Service name and description. Optional. |
| **endpoint**<br/>[Endpoint](#endpoint) | Network location for service access. Must be specified if service is intended for access from outside the virtual cluster. Optional. |

### RoleServiceAssociation
| Field                           | Description   |
| ------------------------------- | ------------- |
| **roleID**<br/>string           | Identifier for a role within this app definition. |
| **serviceIDs**<br/>string array | Identifiers for services within this app definition that will be present on members of the role. |

## App Configuration

This type defines a particular set of roles and services that will be in use in a deployed virtual cluster.

Note that future versions of KubeDirectorApp will introduce "config choices" that define different configurations which can be selected at deploy-time. Currently however there is only one configuration.

### AppConfig
| Field                                                                        | Description   |
| ---------------------------------------------------------------------------- | ------------- |
| **selectedRoles**<br/>string array                                           | Identifiers of roles that will be active (deployable) by default. If an identified role has a nonzero minimum number of members, then a spec for that role must be included in the KubeDirectorCluster resource spec at deploy-time. If a role is not identified here, any spec provided for it will be ignored. |
| **roleServices**<br/>[RoleServiceAssociation](#roleserviceassociation) array | Identifiers of which services will be active on the members of which roles. |
| **configMeta**<br/>string dictionary                                         | An object with arbitrarily-named string-valued properties. Provides extra information available to the app setup scripts. Optional. |

## App Resource

The top-level object spec and its k8s metadata.

Properties marked with &nbsp;&dagger; will not be present in the KubeDirectorApp resource when it is fetched back from k8s. They can however can be set when creating or editing the resource. They are used to provide defaults for certain per-[role](#role) properties.

### KubeDirectorAppSpec
| Field                                            | Description   |
| ------------------------------------------------ | ------------- |
| **label**<br/>[Label](#label)                    | Description of the app. |
| **distroID**<br/>string                          | Identifier that will remain constant across multiple versions of the same app. |
| **version**<br/>string                           | Identifier for this version of the app. Note that this is the version of the KubeDirectorApp form of the app, not necessarily the version of the application software itself. |
| **configSchemaVersion**<br/>integer              | **Deprecated.** Previously used for managing the schema for config JSON injected into containers for consumption by app setup. No longer used. |
| **defaultImageRepoTag**&nbsp;&dagger;<br/>string | The default Docker image to use when deploying role members. Optional. If omitted, every role must specify its own image. Examples: "my_dockerhub_repo/my_imagename:my_tag" or "quay.io/my_quay_repo/my_imagename:my_tag" |
| **defaultConfigPackage**&nbsp;&dagger;<br/>null or [ConfigPackage](#configpackage) | The default app setup package to use when deploying role members (null indicates "no package"). Optional: defaults to null. |
| **defaultPersistDirs**&nbsp;&dagger;<br/>string array | The default list of filesystem directories to be placed on persistent shared storage for role members (if requested). These should be the app-required directories; KubeDirector itself may need to mount other directories as well. Optional. Pattern per element: `^/.*[^/]$` |
| **roles**<br/>[Role](#role) array                | Definitions of roles that make up the app. |
| **services**<br/>[Service](#service) array       | Definitions of service endpoints that the app can provide. |
| **config**<br/>[AppConfig](#appconfig)           | The selection of active roles and the associations of services with roles. |
| **capabilities**<br/>string array                | A list of Docker capabilities that will be added to the container SecurityContext for each deployed role member. Optional. |
| **systemdRequired**<br/>boolean                  | Whether the app uses systemd to control its services. Optional: defaults to false. |
| | **properties supported by KD v0.5.0+ below** |
| **defaultEventList**<br/>string array            | Specify which KD cluster lifecycle events will cause the app setup package's script to be invoked. May be "configure", "addnodes", or "delnodes", with the possibility of other event types in future releases. Specifying the minimal set of relevant events can result in better configuration behavior when cluster members are down, since in some cases attempts to notify those members can be skipped. (For an app with multiple roles, it is likely that this event list will need to be customized per-[role](#role) using the eventList property there.) Optional: can be left unspecified to request all event notifications. |

### KubeDirectorApp
| Field                                                    | Description   |
| -------------------------------------------------------- | ------------- |
| **apiVersion**<br/>string                                | Must be "kubedirector.hpe.com/v1beta1". |
| **kind**<br/>string                                      | Must be "KubeDirectorApp". |
| **metadata**<br/>[ObjectMeta](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.15/#objectmeta-v1-meta) | Standard object metadata. The name will be used by KubeDirectorCluster to reference this object. |
| **spec**<br/>[KubeDirectorAppSpec](#kubedirectorappspec) | |
