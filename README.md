# Terraform Lab: Launch & CLI Verification Steps

To launch, ensure that Terraform can access your AWS credentials through your preferred method.

Then, run

```terraform init```

```terraform plan -var="db_password=YourStrongPassword"```

```terraform apply -var="db_password=YourStrongPassword"```

Where YourStrongPassword is your desired database password.

## Verifying the infrastructure: VPC

Terraform should complete resource creation and give us our desired outputs:

```
Outputs:

ec2_instance_1_public_ip = "100.54.126.166"
ec2_instance_2_public_ip = "3.88.210.139"
load_balancer_dns = "web-alb-627636061.us-east-1.elb.amazonaws.com"
rds_endpoint = "terraform-20261211033621360400000001.c89oeemkw6sm.us-east-1.rds.amazonaws.com:3306"
```

This is a good clue that everything probably went well, but let's keep verifying requirements.

Get our VPC ID:

```
aws ec2 describe-vpcs --filters "Name=tag:Name,Values=Main-VPC" --query "Vpcs[0].VpcId" --output text
```

Verify that we have 1 private and 1 public subnet in 2 AZs:

```
aws ec2 describe-subnets --filters "Name=vpc-id,Values=<VPC_ID>" \
  --query "Subnets[*].[Tags[?Key=='Name']|[0].Value, AvailabilityZone, CidrBlock, MapPublicIpOnLaunch]" \
  --output table
```

### My Output:

```
-------------------------------------------------------------
|                      DescribeSubnets                      |
+-------------------+-------------+----------------+--------+
|  Public-Subnet-2  |  us-east-1b |  10.0.2.0/24   |  True  |
|  Private-Subnet-2 |  us-east-1b |  10.0.11.0/24  |  False |
|  Private-Subnet-1 |  us-east-1a |  10.0.10.0/24  |  False |
|  Public-Subnet-1  |  us-east-1a |  10.0.1.0/24   |  True  |
+-------------------+-------------+----------------+--------+
```

## Verify EC2:

We will see our instance names given by the variables, their public IPs, the subnets they exist in, and their ids.

```
aws ec2 describe-instances --filters "Name=instance-state-name,Values=running" \
  --query "Reservations[*].Instances[*].[Tags[?Key=='Name']|[0].Value, PublicIpAddress, SubnetId, InstanceId]" \
  --output table
```

### My Output

```
--------------------------------------------------------------------------------------
|                                  DescribeInstances                                 |
+-------------+-----------------+----------------------------+-----------------------+
|  WebServer-2|  3.88.210.139   |  subnet-07ec7801749d759dd  |  i-018271e31332d7685  |
|  WebServer-1|  100.54.126.166 |  subnet-09fd8f2355764ed96  |  i-05f38082c8fa8f2c6  |
+-------------+-----------------+----------------------------+-----------------------+
```

## Security Groups:

We will get our security groups from our created VPC and use those IDs in the second command to see that our SG rules are according to the specifications in the homework.

```
aws ec2 describe-security-groups --filters "Name=vpc-id,Values=vpc-0b214d04aca056f1f" \                                                         
  --query "SecurityGroups[*].[GroupName, GroupId]" --output table
```

```
aws ec2 describe-security-groups --group-ids sg-02cdf9567ab1ceb2e sg-0aa7063b70cc95dd3 \                                                                  
  --query "SecurityGroups[*].[GroupName, IpPermissions]" --output json
```


### My Outputs:

```
-------------------------------------------
|         DescribeSecurityGroups          |
+----------------+------------------------+
|  default       |  sg-074913f3b764b95ab  |
|  rds-sg        |  sg-0aa7063b70cc95dd3  |
|  web-server-sg |  sg-02cdf9567ab1ceb2e  |
+----------------+------------------------+
```

```
[
    [
        "web-server-sg",
        [
            {
                "IpProtocol": "tcp",
                "FromPort": 80,
                "ToPort": 80,
                "UserIdGroupPairs": [],
                "IpRanges": [
                    {
                        "CidrIp": "0.0.0.0/0"
                    }
                ],
                "Ipv6Ranges": [],
                "PrefixListIds": []
            }
        ]
    ],
    [
        "rds-sg",
        [
            {
                "IpProtocol": "tcp",
                "FromPort": 3306,
                "ToPort": 3306,
                "UserIdGroupPairs": [
                    {
                        "UserId": "637910750805",
                        "GroupId": "sg-02cdf9567ab1ceb2e"
                    }
                ],
                "IpRanges": [],
                "Ipv6Ranges": [],
                "PrefixListIds": []
            }
        ]
    ]
]
```

## DB Instances

We can confirm that we are in the right subnets, using mysql, and using port 3306 and the correct SG.

```
aws rds describe-db-instances \
  --query "DBInstances[*].[DBInstanceIdentifier, Engine, DBSubnetGroup.Subnets[*].SubnetIdentifier, Endpoint.Address, Endpoint.Port, VpcSecurityGroups[*].VpcSecurityGroupId]" \
  --output json
```

### My Output:

```
[
    [
        "terraform-20261211033621360400000001",
        "mysql",
        [
            "subnet-028c0a75580a7dbd6",
            "subnet-03845e62b5654598c"
        ],
        "terraform-20261211033621360400000001.c89oeemkw6sm.us-east-1.rds.amazonaws.com",
        3306,
        [
            "sg-0aa7063b70cc95dd3"
        ]
    ]
]
```

## ALB Target Health:

Using our ELB ARN, we can run the command below to see if both of our endpoints are healthy.

```
aws elbv2 describe-target-health --target-group-arn arn:aws:elasticloadbalancing:us-east-1:637910750805:targetgroup/web-tg/e5207403ab81fdc2 \
 --query "TargetHealthDescriptions[*].[Target.Id, TargetHealth.State]" --output table
```

### My Output:

```
------------------------------------
|       DescribeTargetHealth       |
+----------------------+-----------+
|  i-018271e31332d7685 |  healthy  |
|  i-05f38082c8fa8f2c6 |  healthy  |
+----------------------+-----------+
```

Of course, all specific resource IDs should be replaced with the resources created, not my resource IDs.
