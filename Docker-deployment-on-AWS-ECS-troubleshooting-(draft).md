Prerequisites:
* security key for ssh
* jq

# Problems with cluster creation

Get the IP address of the EC2 instance and ssh onto it:

`instanceIP=$( aws ec2 describe-instances --filters "Name=vpc-id, Values=[vpcid]" --query 'Reservations[*].Instances[*].PublicIpAddress' --output json | jq .[]| jq -r .[] ) && ssh ec2-user@$instanceIP -i ~/.ssh/sandpit_shared.euwest2.pem`

Check the output of `/var/log/cloud-init-output.log`

# Hitting dockerhub limits

If you run `ecs-cli ps` and see messages about hitting dockerhub limits:

* Sign up for a pro account for dockerhub
* Authenticate at the command prompt with `docker login`
* ssh onto the instance as above and edit /etc/ecs/ecs.config to include the credentials from your local `.docker/config.json` as per [this link](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/private-auth-container-instances.html)
* Restart the ecs service with `sudo service ecs restart`
* Run the `ecs-cli compose` command again to redeploy the containers

(Note that this is an interim approach- the change to ecs.config will need to be repeated if the EC2 instance is re-created, but it's not recommended to include the dockerhub credentials as environment variables)
