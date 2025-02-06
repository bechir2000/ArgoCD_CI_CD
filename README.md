# Welcome to the Project CI/CD GitLab with Argo CD!


![deploy](images/argocd.png)


## What is GitOps ?
GitOps is a methodology in which Git is at the heart of the delivery automation process. It acts as a “source of truth”, and will be coupled with programs to continually compare the current infrastructure with that described in the Git repository.

## GitOps and Kubernetes
Kubernetes is a great example of what can be done with GitOps, even at its most basic level: creating and deploying YAML/JSON manifests that contain the instructions Kubernetes must apply to create an application.
One of the tools we can do GitOps with is **ArgoCD**.


## ArgoCD
**ArgoCD** is a continuous delivery tool for Kubernetes that enables you to automatically synchronize your application deployments with changes in your Git repositories. By integrating Argo CD into our CI/CD pipeline, we achieve automated deployment whenever a change is detected.

ArgoCD operates by:

- **Monitoring the Git repository**: It watches for changes in the repository, including updates to Helm charts and application configurations.
- **Automatic Synchronization**: When a change is detected, Argo CD automatically triggers a deployment in the Kubernetes cluster to reflect the updates.
- **Declarative Configuration**: The desired state of the application (e.g., version, configuration, image tag) is stored in the Git repository, making the setup declarative and ensuring that the actual deployment state matches the desired state defined in the repository.

One of features of **ArgoCD** compared to its competitors is its WebUI interface to administer clusters.

## Setup
Before we delve more into **ArgoCD**, let's first explain how we organized our work and how **ArgoCD** works. We have 2 repositories: the first one contains the source code and the **.gitlab-ci.yml** file, the second repo contains the Helm Charts.

# Helm Charts
Helm Charts are templates that help deploy, manage, and version applications on Kubernetes. They package all the necessary Kubernetes resources—like Deployments, Services, and ConfigMaps—into a single, reusable unit, making it easier to install and update applications.
This is our chart structure:
```
manifest-repo/
├── Chart.yaml
├── values.yaml
└── templates/
    ├── deployment.yaml
    ├── secret.yaml
    └── service.yaml
```

### `Chart.yaml`
Defines metadata about the Helm chart, such as the chart name, description, version, and application version.

### `values.yaml`
A settings menu for a Helm Chart. It defines all the customizable options for deploying an application on Kubernetes. In this file, you can set how many copies of your app should run (replicaCount), which container image to use (image.repository), and how Kubernetes should handle resources like memory and CPU (resources).

### `templates/`
Contains the Kubernetes manifests that define the app's deployment:

- **`deployment.yaml`**: Creates a Deployment resource, which ensures that the specified number of replicas (replicaCount) of the application are running. The deployment pulls the container image from the repository (image.repository) and applies resource limits (resources). It also includes labels for organizing and selecting pods and allows configuring secrets for pulling images (imagePullSecrets).

- **`secret.yaml`**: Defines the Kubernetes Secret for Docker credentials required to pull the image from the registry.

- **`service.yaml`**: Creates a Service resource, which allows us to communicate with our app. The service type (service.type) determines how it is accessible—such as NodePort for external access. It also defines the port configuration (service.port), mapping it to the container’s internal port (targetPort: 3000).


## How it Works
**ArgoCD** monitors the Git repository where the **Helm chart** resides.
If we take a close look to the **.gitlab-ci.yaml** file, we can see that we have a stage called **deploy**. In fact, after building the Docker image and pushing it to the artifacts, the **update_helm_chart** updates the **values.yaml** file in the **manifest-repo** with the correct Docker image tag. 
We connect to a Gitlab runner, which is a remote VM with Linux installed on it.
The runner securely interacts with our GitLab repository using SSH for authentication, allowing us to clone and push code. After cloning the **manifest_repo**, the runner modifies the Docker tag in the **values.yaml** file, and pushes to the repository.

Now that we updated the Docker tag, and since **ArgoCD** monitors the **Helm chart**, this modification will be detected and will pull the new Docker image and sync the deployment in the Kubernetes cluster.

![deploy](images/deploy.png)

## Pipeline Breakdown
### 1. **Build Stage** 
This job is responsible for building a Docker image of the application and pushing it to a container registry. This ensures that the application is containerized and ready for deployment.

```bash
script:
    - echo $CI_REGISTRY_PASSWORD | docker login -u $CI_REGISTRY_USER --password-stdin $CI_REGISTRY

```
The job logs into the GitLab container registry using the credentials stored in the CI_REGISTRY_USER and CI_REGISTRY_PASSWORD environment variables. The $CI_REGISTRY variable specifies the container registry URL.

```bash
script:
    - docker build -t $IMAGE_TAG .
    - docker push $IMAGE_TAG
```
The docker build command builds a Docker image using the Dockerfile located in the root of the repository.
The docker push command uploads the built Docker image to the container registry specified in the $IMAGE_TAG variable.

### 2. **Deploy Stage** 
The **Update Helm Chart Stage** ensures that the Helm chart's `values.yaml` file is updated with the latest Docker image tag, reflecting the newly built and pushed image.

#### Steps in this stage:
- **Set up SSH Authentication**:
    - The pipeline installs necessary dependencies like `ssh-agent` and `git` 
     After installing the necessary tools, it sets up SSH keys for secure authentication and access to the GitLab repository where the Helm chart resides, ensuring the pipeline can interact with it securely.
      ```bash
        - apt-get update && apt-get install -y openssh-client git
        - mkdir -p /root/.ssh
        - echo "$SSH_PRIVATE_KEY" > /root/.ssh/id_rsa
        - chmod 600 /root/.ssh/id_rsa
        - ssh-keyscan -H gitlab.com >> ~/.ssh/known_hosts
        - eval $(ssh-agent -s)
        - ssh-add /root/.ssh/id_rsa
      ```
- **Clone the Helm Chart Repository**:
    - The pipeline then clones the `manifest-repo`, which contains the Helm chart and navigates to the cloned repository, using the following command:
      ```bash
      git clone git@gitlab.com:bechirbaaziz/manifest-repo.git
      cd manifest-repo
      ```

- **Update the Docker Image Tag**:
    - The `sed` command is used to update the Docker image tag in the `values.yaml` file. The old image tag (`docusaurus:*`) is replaced with the new one, which is based on the current commit hash (`$CI_COMMIT_SHORT_SHA`). This ensures that the `values.yaml` file reflects the latest version of the application:
      ```bash
      sed -i "s/docusaurus:.*/docusaurus:${CI_COMMIT_SHORT_SHA}/g" values.yaml
      ```
      - `sed -i`: In-place editing of the file.
      - `"s/docusaurus:.*/docusaurus:${CI_COMMIT_SHORT_SHA}/g"`: This regular expression searches for the old image tag (starting with `docusaurus:`) and replaces it with the new tag, which includes the commit hash.

- **Commit and Push Changes**:
    - After updating the `values.yaml` file, the pipeline stages the changes (`git add values.yaml`) and commits them with a message (`git commit -am "Update Image"`):
    - Finally, the pipeline pushes the changes back to the GitLab repository.
      This triggers Argo CD to detect the change in the repository and automatically sync the deployment in the Kubernetes cluster, ensuring that the Kubernetes environment is updated with the latest Docker image version.

## Final result :
You will be able to see this Welcome page : 
![deploy](images/home.png)

#### That means : 
You already have a branch with your name in the Main-project repository.\
You successfully cloned the Main-project and now you can start working on your branch.\
You successfully cloned the manifest project to deploy Helm chart.\
ArgoCD is successfully working.\
Your resources have been allocated.\
Once you push a change here, everything will be triggered automatically : your work will be pushed to the Main project in your branch and ArgoCD will deploy these chaneges !