# Setup Local k8s

1. Enable Hyper-V
   1. Enable Hyper-V in BIOS
   1. Enable Hyper-V in Windows features
1. Install Docker for windows
   - reference : https://docs.docker.com/docker-for-windows/install/
1. Enable k8s

   1. Right click `Docker for Windows`

      ![Create a project](./images/enable_k8s.png)

   1. `Settings` > `Kubernetes`

      ![Create a project](./images/enable_k8s2.png)

   1. check `Enable kubernetes`

      ![Create a project](./images/enable_k8s3.png)

1. Uninstall Virtual Box, If it is installed
   - reference: https://stackoverflow.com/a/39989990
