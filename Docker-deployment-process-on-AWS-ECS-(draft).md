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





