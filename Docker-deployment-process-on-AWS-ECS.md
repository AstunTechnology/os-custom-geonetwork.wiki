Prerequisites:
* aws-cli installed and configured
* a user with the appropriate permissions
* a vpc with two subnets
* an application load balancer
* a security group
* this repository cloned or downloaded as (eg os-custom-geonetwork)

Create Cluster:

```
cd os-custom-geonetwork/docker
ecs-cli up --vpc [vpc-id] --capability-iam --region eu-west-2 --cluster docker-geonetwork-ec2 --subnets [subnet1,subnet2] \
--instance-type t3a.large --size 1 --force --keypair sandpit_shared \
--security-group [securitygroupname] --extra-user-data server_prep-os.sh
```

After successful creation (the message "cluster creation succeeded") give it a few minutes and then create the docker containers:

```
ecs-cli compose --file docker-compose.yml --file docker-compose-3.10-ecs-os.yml service up --cluster-config default --launch-type EC2 \
--target-group-arn [loadbalancerarn] \
--container-name geonetwork --container-port 8080 --health-check-grace-period 1800
```
## Deploying updates

Updates to either files in this repository or to the required schema plugins should be committed to the correct branch of the appropriate repository. If required, add a volume mount for the updated file to the GeoNetwork service in https://github.com/AstunTechnology/os-custom-geonetwork/blob/main/docker/docker-compose-3.10-ecs-os-rds.yml#L36

Get the current IP address for the server using:

`aws ec2 describe-instances --filters "Name=vpc-id, Values=[vpc-id]" --query 'Reservations[*].Instances[*].PublicIpAddress' --profile osvpc`

Then SSH onto it using the usual method.

Update this repository and any schema plugins using `git pull`, using `sudo` as required. Then change directory to `os-custom-geonetwork\docker` and execute `customisations-os.sh` to copy the files to their required locations.

Back on your local computer, un-deploy the containers using:

`ecs-cli compose --file docker-compose-3.10-ecs-os-rds.yml service rm -c docker-geonetwork-ec2 --ecs-profile osvpc --region eu-west-2`

Then after a few minutes re-deploy them using 

```
ecs-cli compose --file docker-compose.yml --file docker-compose-3.10-ecs-os.yml service up --cluster-config default --launch-type EC2 \
--target-group-arn [loadbalancerarn] \
--container-name geonetwork --container-port 8080 --health-check-grace-period 1800
```

Note that you may need to repeat the re-deploy task a couple of times if the old deployment is still draining.


