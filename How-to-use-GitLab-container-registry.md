# Create project

1. Create a project
   ![Create a project](./images/gitlab_create_project.png)
   ![Create a project](./images/gitlab_create_project2.png)

# Copy container registry push command

1. `packages` > `Container Registry`
   ![Create a project](./images/gitlab_container_registry.png)

1. Copy container registry push command
   ![Create a project](./images/gitlab_container_registry2.png)

# Generate Access Tokens

1. `Settings`
   ![Create a project](./images/gitlab_token.png)

1. `Access Tokens`
   ![Create a project](./images/gitlab_token2.png)

1. Generate Access Token for docker push
   ![Create a project](./images/gitlab_token3.png)

1. Copy Access Token
   ![Create a project](./images/gitlab_token4.png)

1. Generate Access Token for docker pull
   ![Create a project](./images/gitlab_token5.png)

1. Copy Access Token
   ![Create a project](./images/gitlab_token6.png)

1. Copy User Name
   ![Create a project](./images/gitlab_token7.png)

# Docker push

1. Tag a container image

   ```bat
   > docker tag {image name/id} {GitLab container registry(ex. registry.gitlab.com/seki-takuya-fixer/k8s-sample)}
   ```

1. Docker login

   ```bat
   > docker login {GitLab container registry domain(ex. registry.gitlab.com)} -u {GitLab User Name} -p {GitLab Access Token for docker push}
   ```

1. Docker push

   ```bat
   > docker push {GitLab container registry(ex. registry.gitlab.com/seki-takuya-fixer/k8s-sample)}
   ```
