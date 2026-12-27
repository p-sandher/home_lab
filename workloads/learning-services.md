# Service

Service: Expose an application running in your cluster behind a single outward-facing endpoint, even when the workload is split across multiple backends. 
- A service is a stable endpoint

What is the purpose of a service? 
- An abstration to help you expose groups of pods over a network 
- Deployments create and destroy pods dynamically to match the desired state of your cluster
    - An individual pod is not reliable and durable
    - Each pod has its own IP address, the set of pods can change at any moment in time

Use cases: 
- for exposing a network app that is running as 1 or more pods in your cluster 

How are pods targeted by a service?
- Using `selector`



Documentation
- https://kubernetes.io/docs/concepts/services-networking/service/
- https://kubernetes.io/docs/concepts/overview/working-with-objects/common-labels/