# DevOps Homelab

## Overview 

This repository is my personal homelab documents my journey in designing, building, and maintaining a cloud-native infrastructure environment. The objective is to deepen my understanding of platform engineering and DevOps by building an environment that incorporates technologies and practices commonly used in production systems. 

### Roadmap

Phase 1 - Infrastructure Foundation
Establish a local kubernetes environment and understand its components

- [x] Create a local Kubernetes cluster using Minikube
- [x] Deploy Argo CD using Helm
- [x] Configure access to the Argo CD UI
- [ ] Review Kubernetes control plane components 

Phase 2 - Kubernetes and GitOps Funamentals 
Review Kubernetes resource management and GitOps workflows 

- [ ] Create a Kubernetes Deployment
- [ ] Create a Kubernetes Service
- [ ] Create an Argo CD application
- [ ] Review Kubernetes control plane components 

Phase 3 - Helm Configuration Management 

Phase 4 - Kubernetes Networking 

Phase 5 - Observability 

Phase 6 - CI/CD

Phase 7 - Security

Phase 8 - Automation

Phase 9 - Leveraging AI

### Repostiory Structure
```
home_lab/
├── bootstrap/
│   └── argocd/
├── applications/
├── workloads/
│   └── nginx/
├── infrastructure/
├── learnings_and_fndings/
└── README.md
```

### Learning Methodology 

Each phase follows a learning process: 

1. Identify the problem and its technical requirements 
2. Reserach documentation and available solutions 
3. Understand architecture 
4. Implement 
5. Document findings and knowledge learned


### Getting Started 

Ensure docker is running before starting local Kubernetes cluster. 

`minikube start`

Verify cluster connectivity: `kubectl get nodes`


### Project Status 

In Progress - Phase 2

This is an ongoing personal project. The roadmap will evolve as new technologies, architectural considerations, and learning opportunities are identified.


