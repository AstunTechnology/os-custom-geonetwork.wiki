These pages have been deprecated and the guidance comprised within will not be updated going forward.

# Docker creation of custom GeoNetwork and Elasticsearch images

Prerequisites:
* Git
* docker, docker-compose
* maven
* access to the public registry on ECR

## Custom GeoNetwork

**We're building GeoNetwork from a custom fork from the start as if we need to make any changes to the java code we can then build our own war file and docker image rather than using the default geonetwork one.**

Clone https://github.com/AstunTechnology/custom-geonetwork and check out the **os-310x** branch:

`git clone https://github.com/AstunTechnology/custom-geonetwork.git && git checkout os-310x`

Build war file with es profile (for elasticsearch):

```
cd custom-geonetwork
sudo mvn clean install -DskipTests -Pes
```

Copy war file to `os-custom-geonetwork/docker` (and change to that directory):

`cd web/target && cp geonetwork.war ../../../os-custom-geonetwork/docker && cd !$`

Build image and check it's present:

```
docker build --no-cache . -t os-geonetwork:v0
docker images -a
```

Get login details from AWS ECR and temporarily authenticate your local docker:

`aws ecr-public get-login-password --region us-east-1 | docker login --username AWS --password-stdin public.ecr.aws
`

Create repository:

`aws ecr-public create-repository --region us-east-1 --repository-name os-custom-geonetwork` 

Tag image and push to ECR. You can see the `registryid` in the image reference in the docker file.

```
docker tag os-geonetwork:v0 public.ecr.aws/[registryid]/os-custom-geonetwork
docker push public.ecr.aws/[registryid]/os-custom-geonetwork
```

## Custom ElasticSearch

**We're building a custom ElasticSearch container so we can pre-load it with the GeoNetwork indices (after checking whether they already exist)**

In the current repository (eg `os-custom-geonetwork`) change to the `docker/elasticsearch` directory.

Build image and check it's present:

```
docker build --no-cache . -t os-elasticsearch:v0
docker images -a
```
Get login details from AWS ECR and temporarily authenticate your local docker:

`aws ecr-public get-login-password --region us-east-1 | docker login --username AWS --password-stdin public.ecr.aws`

Create repository:

`aws ecr-public create-repository --repository-name os-elasticsearch` 

Tag image and push to ECR:

```
docker tag os-elasticsearch:v0 public.ecr.aws/[registryid]/os-elasticsearch
docker push public.ecr.aws/[registryid]/os-elasticsearch
```