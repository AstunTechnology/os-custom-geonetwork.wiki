Prerequisites:
* Git
* docker, docker-compose
* account ID for authenticating with AWS ECR
* maven
* a registry on ECR

## Custom GeoNetwork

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

`aws ecr get-login-password --region eu-west-1 | docker login --username AWS --password-stdin [accountID].dkr.ecr.eu-west-1.amazonaws.com`

Create repository:

`aws ecr create-repository --repository-name os-custom-geonetwork` 

Tag image and push to ECR:

```
docker tag os-geonetwork:v0 [accountID].dkr.ecr.eu-west-1.amazonaws.com
docker push [accountID].dkr.ecr.eu-west-1.amazonaws.com/os-custom-geonetwork
```

## Custom ElasticSearch

TBD




