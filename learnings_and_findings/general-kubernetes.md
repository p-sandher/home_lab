# Learnings

## Kubernetes Dry Runs

When introducing new infrastructure or modifying existing resources in a Kubernetes cluster, it is good practice to perform a dry run before applying changes.

There are two dry-run modes: client and server.

`kubectl apply -f <file-path> --dry-run=<client-or-server>`

| Behaviour | Client | Server |
|---|---|---|
| Persists resources | No | No |
| Requires cluster connectivity | May require it | Yes |
| Manifest and schema validation | Yes, subject to available schema and validation settings | Yes |
| Authorization of proposed changes | No | Yes |
| Admission controllers and webhooks | No | Where applicable |
| Resource quota checks | No | Where applicable |
| Server-side defaulting | No | Yes |
| Validates container image availability | No | No |
| Validates successful pod scheduling | No | No |

Server-side dry runs process the request through the Kubernetes API server, including applicable validation, authorization and admission checks, without persisting the resource.

A successful dry run does not guarantee that the application will run successfully.

## Resource Management for Pods and Containers

### Requests

Resource requests are used by the Kubernetes scheduler to determine which node has sufficient available resources to accommodate a Pod.

A container may consume more resources than its request, provided that sufficient resources are available and its configured limits permit it.

For example, a container with a memory request of 256Mi running on a node with 8Gi of memory may consume more than 256Mi if additional memory is available and its memory limit allows it.

### Limits

Resource limits constrain the amount of CPU or memory a container can consume.

CPU and memory limits are enforced differently:

- CPU: The container is throttled when it attempts to exceed its CPU limit.
- Memory: The container may be terminated by the kernel's out-of-memory mechanism when it exceeds its memory limit.

### Resource Units

- 1000m CPU = 1 CPU core.
- 250m CPU = 0.25 CPU cores.
- Mi represents mebibytes.
- Gi represents gibibytes.


## Nginx Deployment 

Deployment: Manages rollouts and desired configuration
ReplicaSet: Maintains the desired number of pods
Pod: Runs the nginx container


### References

- https://kubernetes.io/docs/reference/using-api/api-concepts/#dry-run
- https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/
- https://kubernetes.io/docs/concepts/workloads/controllers/deployment/

