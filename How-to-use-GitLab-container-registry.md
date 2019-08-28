# Create project

1. Create a project
   [![gitlab_create_project.png](./images/gitlab_create_project.png)](./images/gitlab_create_project.png)
   [![gitlab_create_project2.png](./images/gitlab_create_project2.png)](./images/gitlab_create_project2.png)

# Copy container registry push command

1. `packages` > `Container Registry`
   [![gitlab_container_registry.png](./images/gitlab_container_registry.png)](./images/gitlab_container_registry.png)

1. Copy container registry push command
   [![gitlab_container_registry2.png](./images/gitlab_container_registry2.png)](./images/gitlab_container_registry2.png)

# Generate Access Tokens

1. `Settings`
   [![gitlab_token.png](./images/gitlab_token.png)](./images/gitlab_token.png)

1. `Access Tokens`
   [![gitlab_token2.png](./images/gitlab_token2.png)](./images/gitlab_token2.png)

1. Generate Access Token for docker push
   [![gitlab_token3.png](./images/gitlab_token3.png)](./images/gitlab_token3.png)\_

1. Copy Access Token
   [![gitlab_token4.png](./images/gitlab_token4.png)](./images/gitlab_token4.png)

1. Generate Access Token for docker pull
   [![gitlab_token5.png](./images/gitlab_token5.png)](./images/gitlab_token5.png)

1. Copy Access Token
   [![gitlab_token6.png](./images/gitlab_token6.png)](./images/gitlab_token6.png)

1. Copy User Name
   [![gitlab_token7.png](./images/gitlab_token7.png)](./images/gitlab_token7.png)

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

1. k8s set context
   TBD
