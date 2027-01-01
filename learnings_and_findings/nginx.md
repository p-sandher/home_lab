# NGINX

NGINX was the first application deployed using Argo CD.

The following manifests were used: 

1. `applications/nginx.yaml`: Defines the Argo CD Application
2. `workloads/nginx/deployment.yaml`: Defines the NGINX workload and its desired config 
3. `workloads/nginx/service.yaml`: Stable network endpoint for accessing NGINX

## Resource Creation Breakdown

| Resource | Created by | 
| :--- | :---: | ---: |
| Left-aligned | Center-aligned | Right-aligned |
| Application | Manually using kubectl | 
| Deployment | Argo CD | 
| Service | Argo CD | 
| ReplicaSet | Kubernetes Deployment controller | 
| Pod | Kubernetes ReplicaSet controller | 
| EndpointSlice | Kubernetes EndpointSlice controller | 

### Flow

1. The NGINX Application is registered with Argo CD.
2. Argo CD retrieves the desired configuration from Git.
3. Argo CD synchronizes the Deployment and Service resources.
4. The Deployment controller creates and manages a ReplicaSet.
5. The ReplicaSet controller creates a single Pod, as the desired replica count is set to 1.
6. The EndpointSlice controller identifies Pods matching the Service selector and maintains an EndpointSlice containing their network addresses.

## Endpoints

- An EndpointSlice contains network information about the backend endpoints associated with a Kubernetes Service.

- The EndpointSlice controller identifies Pods matching the Service selector

- IP address of the NGINX Pod corresponds to the address listed in the EndpointSlice
Observation: After deleting the pod, the IP address of the new pod is reflected in the endpoint slice

## Experimenting with Configuration Drift 

Manually scaled the Deployment from 1 replica to 3 replicas without modifying the configuration
`kubectl scale --namespace=nginx deployment/nginx-deployment --replicas=3`

Observations: 
- Kubernetes created two additional Pods to satisfy the updated replica count.
- The live Deployment contained three replicas, while the Git manifest specified one replica.
- Argo CD detected the difference and reported the Application as OutOfSync.
- Argo CD did not automatically correct the replica count because auto sync was not enabled.

After Manual Sync: 
- The Deployment's replica count returned to 1.
- Kubernetes terminated the two additional Pods.
- Argo CD reported the Application as healthy, and the live replica count matched the desired configuration stored in Git.