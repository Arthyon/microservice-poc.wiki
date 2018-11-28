TODO

`docker-compose -f docker-compose.yml up` to not use override.

Docker node best practices: https://github.com/nodejs/docker-node/blob/master/docs/BestPractices.md

For production: https://nodesource.com/blog/8-protips-to-start-killing-it-when-dockerizing-node-js/

Kubernetes+Azure Devops
https://medium.com/@marcodesanctis2/a-build-and-release-pipeline-in-vsts-for-docker-and-azure-kubernetes-service-aks-41efc9a0c5c4

Kubernetes .Net
https://docs.microsoft.com/en-us/azure/aks/tutorial-kubernetes-deploy-application

Api Management with Kubernetes
http://fizzylogic.nl/2017/06/16/how-to-connect-azure-api-management-to-your-kubernetes-cluster/

# Kubernetes
Must create namespace equal to release stage before running. (Because of azure devops attempting to upload secret before running yml where namespace is defined).

`kubectl create namespace <namespace name>` for each environment. Namespace must be lowercase
