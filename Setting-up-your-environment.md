# Clone repository
- SSH: `git clone git@github.com:Arthyon/microservice-poc.git`
- HTTPS: `git clone https://github.com/Arthyon/microservice-poc.git`

# Install tools

This proof of concept needs these applications to run:
- Docker
- Some version of local Kubernetes
- Helm
- [Optional]: Visual Studio Code

## Docker

Follow the [official guide](https://docs.docker.com/install/).

### Note for windows-users
This PoC uses volume mounting while developing to reduce the need for image rebuilding. To get this working, you need to share the drive you cloned the repository to. Follow [this guide](https://docs.docker.com/docker-for-windows/#shared-drives) to share the whole drive.

 You will most likely encounter issues when mounting the drive. Check out [this section](https://github.com/Arthyon/microservice-poc/wiki/Troubleshooting#on-windows-issues-with-volume-mounting) of the troubleshooting-guide for help.

## Kubernetes

For windows users, the easiest way is to enable Kubernetes in the Docker-client (`Settings -> Kubernetes -> Enable Kubernetes).

If you are not using the built in Kubernetes, [Minikube](https://kubernetes.io/docs/tasks/tools/install-minikube/) is the best tool. 

**Note**: The rest of the documentation assumes your local Kubernetes-installation has direct access to the locally built docker images without needing to push them to a container registry. Check out [this guide](https://github.com/kubernetes/minikube/blob/0c616a6b42b28a1aab8397f5a9061f8ebbd9f3d9/README.md#reusing-the-docker-daemon) for connecting Minikube and Docker together.

## Helm
[Installation instructions](https://github.com/helm/helm/blob/master/docs/install.md).

You do not need a local Tiller-installation.

## Visual Studio Code

It is of course possible to use any editor, but the debugging capability in this repo is written for VSCode. You have to figure out how to debug node and .Net in docker for your editor of choice.

Follow [this guide](https://code.visualstudio.com/docs/setup/setup-overview) for your OS to set up VSCode.
Note for Arch-users: I have not been able to get all features to work correctly using the OSS version of code from the repositories. Use the AUR-package for the MS-branded version, [visual-studio-code-bin](https://aur.archlinux.org/packages/visual-studio-code-bin/)

Optional extensions (install from inside the editor): 
- `C#` will give proper intellisense for the .Net-projects
- `Docker` provides syntax highlighting to Dockerfiles
- `Kubernetes` provides syntax highlighting to kubernetes yaml-files

Since we're using a non-standard naming for cloud dockerfiles, you can add this to the user settings to still get syntax highlighting:
`
 "files.associations": {
    "Dockerfile-cloud": "dockerfile"
  }
`

# Test your setup
Open a new terminal and run these commands:
- `docker`
- `kubectl`
- `helm`

If all commands are recognized you're good to go.
Refer to the section [[Development workflow|Development-workflow]] to start developing or [[Architecture overview|Architecture-overview]] for a description of the architecture.
