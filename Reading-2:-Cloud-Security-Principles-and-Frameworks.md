David Siebert 
11JUL2023

# Readings: Cloud Security Principles and Frameworks


## Reading
[AWS Architecture Blog - Compute Abstractions on AWS: A Visual Story](https://aws.amazon.com/blogs/architecture/compute-abstractions-on-aws-a-visual-story/)

## Bookmark and Review
[13 Compliance Frameworks for Cloud-based Orgs](https://www.horangi.com/blog/13-compliance-frameworks-for-cloud-based-organizations)
[Cloud Security Alliance (CSA)](https://cloudsecurityalliance.org/)
[Cloud Controls Matrix (CCM)](https://cloudsecurityalliance.org/research/cloud-controls-matrix/)
[CSA Security Guidance for Cloud Computing](https://cloudsecurityalliance.org/research/guidance/)


- Explain the levels of abstraction in AWS to someone without a technical background.

The instance (or virtual machine) abstraction - The guest maintains their personal operation/system, the host AWS maintains the hardware that the guest operates.


The container abstraction - Similiar to a virtual machine, but with softer boundaries. Container technology virtualizes an operating system so that you can run separated applications with different (and often incompatible) software dependencies.


The function abstraction - AWS LAMBA - Instead of running a VM or Container to run your code, Lambda allows you to upload your code and let AWS figure out how to run it at scale.

The bare metal abstraction - also known as the no abstraction. access to the physical resources for applications that take advantage of low-level hardware features that are not always available or fully supported in virtualized environments, and also for applications intended to run directly on the hardware or licensed and supported for use in non-virtualized environments.

The full container abstraction - The ability of the guest to control or allows AWS control of said instances


- What are the control plane and data plane responsible for in container abstraction?

A containers control plane that is responsible for exposing the API and interfaces to define, deploy, and lifecycle containers. This is also sometimes referred to as the container orchestration layer.

A containers data plane that is responsible for providing capacity (as in CPU/Memory/Network/Storage) so that those containers can actually run and connect to a network. From a practical perspective this is typically a Linux host or less often a Windows host where the containers get started and wired to the network.

- Where does AWS Lambda fall in the layers of abstraction and what makes it so special?

Instead of running a VM or Container to run your code, Lambda allows you to upload your code and let AWS figure out how to run it at scale. This is special incomparison as it allows you to run a code without the need to configure the workspace for that code. 

