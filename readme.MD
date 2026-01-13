# Terraform AWS VPC

This module creates the following resources
* VPC
* IGW
* 2 public subnets in us-east-1a and us-east-1b AZ
* 2 private subnets in us-east-1a and us-east-1b AZ
* 2 database subnets in us-east-1a and us-east-1b AZ
* 1 public route tble
* 1 private route tble
* 1 database route tble
* 1 Elastic IP for NAT
* NAT gateway in public subnet 1a AZ
* IGW route is added to public route table
* NAT gataway route to private and database route tables
* Route table association with subnets
* VPC to default VPC peering
* public route table to default VPC route
* default VPC main route table to created VPC route

### inputs

* VPC-cidr -required user must supply the cidr for VPC
* project_name - required. user must supply the project name
