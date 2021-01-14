Prerequisites:
* security key for ssh
* jq

# Problems with cluster creation

Get the IP address of the EC2 instance and ssh onto it:

`instanceIP=$( aws ec2 describe-instances --filters "Name=vpc-id, Values=[vpcid]" --query 'Reservations[*].Instances[*].PublicIpAddress' --output json | jq .[]| jq -r .[] ) && ssh ec2-user@$instanceIP -i ~/.ssh/sandpit_shared.euwest2.pem`

Check the output of `/var/log/cloud-init-output.log`