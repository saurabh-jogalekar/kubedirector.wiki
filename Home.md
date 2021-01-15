## What is KubeDirector?

**KubeDirector** uses standard Kubernetes (K8s) facilities of custom resources and API extensions to implement stateful scaleout application clusters. This approach enables transparent integration with K8s user/resource management and existing K8s clients and tools.

In broad terms, KubeDirector is a "custom controller" (itself deployed into K8s) that watches for custom resources of a given type to be created or modified within some K8s namespace(s). On such an event, KubeDirector uses K8s APIs to create or update the resources and configuration of a cluster to bring it into accordance with the spec defined in that custom resource.

Unlike some other custom controller implementations, KubeDirector does not tie a custom resource definition to a particular type of application, or contain hardcoded application-specific logic within the controller. Instead application characteristics are defined by metadata and an associated package of configuration artifacts.

[[images/director_concepts.png]]

This separation of responsibilities has several useful characteristics, including:

* Application experts -- within or outside the organization running KubeDirector -- can enable application deployment without writing "Go" code or understanding the operation of custom controllers. This includes easily making incremental changes to adopt new versions of an application or tweak the setup choices exposed to the end user.

* Site administrators can easily manage which application types and versions are available within an organization, without undergoing a custom controller code upgrade that could potentially disrupt operations.

* End users can launch and reconfigure clusters using familiar K8s tools, selecting from application-specific choices provided to them by the experts.

## KubeDirector Overview

KubeDirector concepts can be approached from three perspectives:

* [[App Definition Authoring for KubeDirector|App-Definition-Authoring-for-KubeDirector]]
* [[Cluster Deployment with KubeDirector|Cluster-Deployment-with-KubeDirector]]
* [[KubeDirector Architecture Overview|KubeDirector-Architecture-Overview]]

A first-time reader should approach those topics in the above order.

## KubeDirector Data Formats

For KubeDirector 0.4.0 and later:

* [[KubeDirectorApp Definition|KubeDirectorApp-Definition]] specifies the KubeDirectorApp object used for app definition authoring.
* [[KubeDirectorCluster Definition|KubeDirectorCluster-Definition]] specifies the KubeDirectorCluster object used for virtual cluster deployment.
* [[KubeDirectorConfig Definition|KubeDirectorConfig-Definition]] specifies the KubeDirectorConfig object used for administrative configuration of KubeDirector.

If you need to reference archived information about alpha versions of KubeDirector resources, you can clone `https://github.com/bluek8s/kubedirector.wiki.git` and check out the `alpha-archive` tag.