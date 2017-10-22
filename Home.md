Welcome to the website-automation wiki!

1	Create repository on GitHub

2	Create folders on repo as WebSite (Php Codes) and Development-Infrastructure 

3	Put CloudFormation templates, Bootstrap and AWS Creation Scripts, Ansible Playbooks and WebSite on GitHub Repos

4	Create a EC2 role that has the admin access for all AWS resources (Attach AdministratorAccess Policy)

5	Create a t2.micro AmazonLinux server (AutomationServer) for all automations in order to trigger creating infrastructure, and use bootstrap script in repo. (keep KeyPair, it will be also be used for automated EC2 Servers)

6	Give created role to EC2 before lauching.

7	All CloudFormation stacks will be run in the bootstrap script so that check environment details in AWS.

8	Create AMI from AutomationServer and create a new Server in newly created VPC in order to automate app installations. Terminate old one.

5	Install apache, php5 on web-servers by triggering necessary ansible playbooks in new AutomationServer.

6	Deploy website on web-servers by triggering necessary ansible playbooks

7	check whether website is on-line
