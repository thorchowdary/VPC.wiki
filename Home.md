Welcome to the VPC Wiki!

virtual private network:(vpc)
------------------------------------------------------------------------------------
it is a network layer, it is for security purposes and it has a group of private ip addresses
by default the name itself suggest vpc is private and all ips addresses are private

key components of vpc:
----------------------
* NAT-GW(will have elastic Ip)
* IG-GW
* VPC - endpoint

creating vpc:
------------------------------------------------------------------
* We have to give the ipv2_cidr range
* 10.0.0.0/25  ---- x.x.x.x/n --- 255.255.255.255/n
* y = 32-n
* 2^n no.of the IP address will be allocated to vpc
* now we have to divide them into the subnets

### Generally, we will create these 3 subnets (private subnets, (private, data subnets, and public subnets)
* we will create subnets in all availability zones to make it HA(High availability)
* we will create a private subnet first and we will allocate more IP addresses to it( we are creating it first because 
  since more traffic will be in the private subnet(app subnet) so will allocate more IP's so that we can manage IP's for other subnets if we create less                     usage IP addresses
first, we end up with a shortage of IP's)


steps:
==========================
how to create vpc 
* account---region---
   ask: naming convention 
   dev-vpc 
* cidr range :10.0.0.0/16 
* subnet decision 

1) create vpc --CIDR -10.0.0.0/16 
   * note: enable dns hostname in vpc settings

2) create subnets 
   * dev-private-1a-subnet1 /18 - 10.0.0.0/18---check last ip 10.0.63.254
   * dev-private-1b-subnet2 /18 - 10.0.64.0/18---check last ip 10.0.127.254
   * dev-private-1c-subnet3 /18 - 10.0.128.0/18---check last ip address 10.0.191.254

   * dev-data-1a-subnet1 /21- 10.0.192.0/21--check last ip 10.0.199.254--- 	
   * dev-data-1b-subnet2 /21- 10.0.200.0/21--check last ip 10.0.207.254
   * dev-data-1c-subnet3 /21- 10.0.208.0/21--check last ip 10.0.215.254

   * dev-public-1a-subnet1 /21 - 10.0.216.0/21--check last ip 10.0.223.254
   * dev-public-1b-subnet2 /21 - 10.0.224.0/21---check last ip 10.0.231.254
   * dev-public-1c-subnet3 /21 - 10.0.232.0/21 --check last ip 10.0.239.254 
note: convert private to public by changing auto-assign public IP assignment

3) create igw and attach to vpc
4) create nat-gw in a public subnet, observe allocate eip 
5) create route tables
   *    associate public subnets into public-route
   *    associate private subnets into private-route 

**Edit routes:** 
  * public route---0.0.0.0/0---igw
  * private route---0.0.0.0/0--nat-gw 

0.0.0.0/0----igw---public route----publicSubnet---alb/bastion---

igw---vpc  public route------publicSubnet  nat-gw  privateSubnets

lab: telnet/nc test from Bastion to Apache 
create timeout and solve it. 

why vpc endpoint:
----------------------
to access s3 from ec2 we have to go via nat-gw----internet---s3 which may lead 
hackers can hack and the cost is also more because bills will come for the network out

in order to overcome the issue we use vpc-endpoint which will communicate within
aws network, if you want to access any AWS services, it won't take packets out to the internet 
and to s3 

without VPC-endpoint:
-----------------------
ec2------nat-gw----internet-----s3

with vpc endpoint:
-----------------------
ec2-----nat-gw---vpc-endpoint---s3

vpc endpoint:
----------------
if you want to access aws service within vpc
* ---Don't go via nat-gw
* ---create vpc endpoint and map it to the private route table

vpc endpoint types:
----------------------
* 1. Gateway endpoint
* 2. interface endpoint

I wanted to access the s3 bucket from private subnet/private ec2
by default vpc/private subnet goes via nat-gw to s3 
if we wanted to avoid, create endpoints

we have to route vpc endpoint to the private route table since we are using
VPC endpoint to make the connection secure and to make less cost since initially
we are going out with nat-gw to any aws service and internet
now with VPC endpoint, it may lead to cost-effective 
in aws the cost is for network out which is nat-gw in our case
so we are replacing the nat-gw with the endpoint to communicate within aws 
network, which will reduce the cost


ec2----nat-gw---vpc endpoint -----aws services

-------------------------------
mistake I did and solved it
-------------------------------

I created nat-gw in a private subnet and routed in private route table
and I log in to the ec3 via Bastion and tryied installing packages but 
getting time out, I was debugging using Amazon reachability analyzer from Apache 
to Bastion and versa and I did not find any problem

later I went and looked on in which subnet I kept my NAT-GW I kept it in a private subnet
it is supposed to be in the public subnet 
I created one more nat-gw in the public subnet 
and routed into the private route table and it worked
"here is the mistake we should create nat-ge I public subnet not in private subnet"

why do we need to create nat-gw only in the public subnet:.?
because:
your ec2 will be in a private subnet, in order to come from private to public we need a bridge
kind of thing to come, so NATGW is the bridge between private and public

by the way, to go inside the subnets i.e into the EC2's we use igw
from ec2 to outside we use nat-gw(allocated elastic ip)
*** max 5 elastic IP's for the region

---------------------------------------------------

if I wanted to track how many requests/how many IP's are coming and how many
IP's are rejecting/inbound/outbound flows we use "VPC flow logs"