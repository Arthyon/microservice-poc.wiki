...

# Setting up Kubernetes with Azure Devops
...

# Configuring the environment
...



***
Notes:

Kubernetes+Azure Devops
https://medium.com/@marcodesanctis2/a-build-and-release-pipeline-in-vsts-for-docker-and-azure-kubernetes-service-aks-41efc9a0c5c4

Kubernetes .Net
https://docs.microsoft.com/en-us/azure/aks/tutorial-kubernetes-deploy-application

Api Management with Kubernetes
http://fizzylogic.nl/2017/06/16/how-to-connect-azure-api-management-to-your-kubernetes-cluster/

# Kubernetes
Must create namespace equal to release stage before running. (Because of azure devops attempting to upload secret before running yml where namespace is defined).

`kubectl create namespace <namespace name>` for each environment. Namespace must be lowercase