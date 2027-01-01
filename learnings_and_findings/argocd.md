# Argo CD

## Overview

Argo CD is a declarative GitOps continuous delivery tool for Kubernetes. It continously compares the desired state defined in Git with the live state of the Kubernetes cluster, idenitifies differences, and provides mechanisms to syncrhonize resources. 

## Core Concepts 

**Copied directly from (Argo CD Documentation)[https://argo-cd.readthedocs.io/en/stable/core_concepts/]**

- **Application** A group of Kubernetes resources as defined by a manifest. This is a Custom Resource Definition (CRD).
- **Application source type** Which Tool is used to build the application.
- **Target state** The desired state of an application, as represented by files in a Git repository.
- **Live state** The live state of that application. What pods etc are deployed.
- **Sync status** Whether or not the live state matches the target state. Is the deployed application the same as Git says it should be?
- **Sync** The process of making an application move to its target state. E.g. by applying changes to a Kubernetes cluster.
- **Sync operation status** Whether or not a sync succeeded.
- **Refresh** Compare the latest code in Git with the live state. Figure out what is different.
- **Health** The health of the application, is it running correctly? Can it serve requests?
- **Tool** A tool to create manifests from a directory of files. E.g. Kustomize. See Application Source Type.
- Configuration management tool See Tool.
- Configuration management plugin A custom tool.

## Architecture 

1. `argocd-server`: Exposes the API consumed by the web interface and CLI
2. `argocd-repo-server`: Retrieves repositories, maintains a local repository cache, and generates Kubernetes manifests
3. `argocd-application-controller`: Monitors applications, compares desired and live states, performs synconization, and updates application status 
4. `argocd-redis`: Provides caching to reduce requests sent to Kube API and Git provider. 
5. `argocd-dex-server`: Provides integration and authentication with external identity providers.
6. `argocd-notifications-controller`: Sends notifications based on applicaiton events and conditions
7. `argoc-applicationset-controller`: Generates and manages Application resources using templates and generators.
Resource: https://argo-cd.readthedocs.io/en/stable/developer-guide/architecture/components/

### Flow Sequence 

![ArgoCD Flow Diagram](/home_lab/learnings_and_findings/images/argocd-flow-chart.png)

1. `argocd-application-controller` detects an Application resource 
2. `argocd-repo-server` fetches the configuration from the specified repository and generates Kubernetes manifest
3. `argocd-application-controller` gets the live state from the Kubernetes API server 
4. desired and live states are compared 
5. Application's synchronization and health statuses are updated 
6. Auto sync (or manual depending on sync policy)


1. Application custom resource is created in Kubernetes.
2. Application controller detects the resource and reads its specification.
3. Application controller requests the desired manifests from the repository server.
4. Repository server retrieves the configuration from the specified repository, revision, and directory.
5. Repository server generates Kubernetes manifests
6. Application controller obtains information about the live resources from the Kubernetes API.
7. desired and live states are compared.
8. Application controller updates the synchronization and health statuses.
9. Synchronization occurs manually or automatically (depends on sync policy)

## Custom Resource Definitions (CRDs)

1. Application: Defines an individual applications managed by Argo
2. ApplicationSet: Generates and manages multiple Applications (especially different clusters)
3. AppProject: Defines restrictions on repositories, destination clusters, namespaces, and resource types 

Reference of Example Application Specification: 
- https://argo-cd.readthedocs.io/en/latest/user-guide/application-specification/
- https://argo-cd.readthedocs.io/en/stable/operator-manual/architecture/

Reference of ApplicationSet: https://argo-cd.readthedocs.io/en/latest/operator-manual/applicationset/

#### Note on Destination Cluster 

When deploying workloads to the same Kubernetes cluster where Argo CD is running, the following internal API server address can be used:

```
destination:
  server: https://kubernetes.default.svc
```
This allows Argo CD to communicate with the Kubernetes API server through the cluster's internal Service rather than using the external endpoint configured in the local kubeconfig.

## Application Registration 

Applications were registering with Argo CD delaratively with the following command: 

`kubectl apply -f applications/nginx.yaml`

The Argo CD controller will detect any new changes. 

Deployment and Service manifests aren't applied manually, Argo CD is responsible for retrieving and applying these resources during synchronization. 

## Refresh vs. Sync

- Refresh: Re-evaluates the desired and live states
- Hard refresh: Drops the manifest cache (and clears cached comparison state), re-runs Helm/Kustomize/plugins to rebuild manifests, and re-evaluates drift
- Sync: applies hte desired configuration to Kubernetes

Resources: 
- https://argo-cd.readthedocs.io/en/stable/core_concepts/
- https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/

## Health Status 

This is best described using this documentation: 

## Setting Up Argo

Following this documentation: https://artifacthub.io/packages/helm/argo/argo-cd

1. `helm repo add argo https://argoproj.github.io/argo-helm`
2. `helm repo update`
3. `helm install my-argo-cd argo/argo-cd --version 10.20.0 --namespace argocd --create-namespace --values bootstrap/argocd/values.yaml`

Note: Currently, no custom values are used. All default values

## Personal Troubleshooting Experience 

1. NGINX Application Registration 

```
NAME    SYNC STATUS    HEALTH STATUS
nginx   Unknown        Healthy
```

Observations:
- namesapce and workload resources were not created 

Solution:
- GitHub repo was set to private and repo authentication was not configured in Argo CD. 
- Issue was resolve after making the repo public 

2. Argo Authentication 

- Argo creates an initial admin account once its installed
- The password is stored as a Kubernetes Secret `argocd-initial-admin-secret`
- This can be easily found using `K9s` and decoding the password as its represented using Base64 encoding