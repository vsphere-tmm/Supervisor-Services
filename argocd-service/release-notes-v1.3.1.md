# ArgoCD Service v1.3.1 Release Notes

ArgoCD Service v1.3.1 is a maintenance release for Supervisor Service and VMware Cloud Foundation (VCF) Service deployments. It updates the bundled Argo CD versions and improves the reliability of target management and service upgrades.

## What's New

### Updated Bundled Argo CD Versions

ArgoCD Service v1.3.1 bundles the following upstream Argo CD versions:

- Argo CD v3.5.8
- Argo CD v3.4.14

This release also includes security fixes for Argo CD and service dependencies.

### More Reliable Management of Registered Targets

ArgoCD Service now periodically rechecks registered vSphere Namespaces and VMware vSphere Kubernetes Service (VKS) clusters. These checks detect changes made outside the service, such as a deleted namespace or revoked access to a target.

## Fixed Issues

### Avi Load Balancer Connectivity

Fixed intermittent interruptions to the Argo CD UI and API during service reconciliation on Supervisors using Avi Load Balancer.

### Existing Instance Compatibility After a Service Upgrade

Upgrading ArgoCD Service from v1.2.0 to v1.3.0 could leave existing Argo CD v3.4.4 instances in a failed state. With ArgoCD Service v1.3.1, these instances can continue running at their current version. To change their configuration, upgrade them to a version bundled with v1.3.1. You can include the configuration changes in the instance upgrade request.

After upgrading the service to v1.3.1, you can continue to run and configure existing Argo CD v3.4.9 and v3.5.3 instances at their current versions. We recommend upgrading these instances to Argo CD v3.4.14 and v3.5.8, respectively, to get the latest fixes bundled with v1.3.1.

## Upgrade and Operational Notes

Upgrade to v1.3.1 from ArgoCD Service v1.2.x or v1.3.0. Before upgrading from v1.2.x, upgrade any instances running Argo CD versions earlier than v3.4 to an available v3.4.x version.
