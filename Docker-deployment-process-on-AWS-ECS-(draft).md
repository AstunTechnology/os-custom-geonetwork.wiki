Prerequisites:
* aws-cli installed and configured
* a user with the appropriate permissions
* a vpc with two subnets
* an application load balancer
* a security group
* this repository cloned or downloaded as (eg os-custom-geonetwork)

Create Cluster:
`cd os-custom-geonetwork/docker`
`ecs-cli up --vpc [vpc-id] --capability-iam --region eu-west-2 --cluster docker-geonetwork-ec2 --subnets [subnet1,subnet2] --instance-type t3a.xlarge --size 1 --force --keypair sandpit_shared --security-group [securitygroupname] --extra-user-data server_prep-os.sh`




