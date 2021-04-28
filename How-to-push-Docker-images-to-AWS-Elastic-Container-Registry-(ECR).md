## To push Docker images to AWS Elastic Container Registry (ECR):

* Log in as **power_user** to have AWS CLI credentials
   * For example, if using JPL provided script: **aws-login-pub -r us-west-2**

* Create repository for the container in ECR if it does not exist (select _ECR->Create Repository_ from AWS Console)
   * We will use public repository **public.ecr.aws/o1g8v9b3/its-live** in all example commands here

* Retrieve an authentication token and authenticate your Docker client to your registry
   * **aws ecr-public get-login-password --region us-west-2 | docker login --username AWS --password-stdin public.ecr.aws/o1g8v9b3**

* Tag locally built image for the ECR repository:
   * **docker tag local_image:tag public.ecr.aws/o1g8v9b3/its-live:latest**

* Push newly tagged image to newly created AWS repository:
   * **docker push public.ecr.aws/o1g8v9b3/its-live:latest**
