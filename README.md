# home_lab

## Setting up ArgoCD Instance 

Following this documentation: https://artifacthub.io/packages/helm/argo/argo-cd

1. `helm repo add argo https://argoproj.github.io/argo-helm`
2. `helm repo update`
3. `helm install my-argo-cd argo/argo-cd --version 10.20.0 --namespace argocd --create-namespace --values bootstrap/argocd/values.yaml`

Note: Currently, no custom values are used. All default values

