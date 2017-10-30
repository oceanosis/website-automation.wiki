# The website-automation wiki!
## Environment Prerequsites
1. Create repository on GitHub
2. Create folders on repo as WebSite (Php Codes) and Development-Infrastructure 
3. Put CloudFormation templates, Bootstrap and AWS Creation Scripts, Ansible Playbooks and WebSite on GitHub Repos
4. Create a EC2 role that has the admin access for all AWS resources (Attach AdministratorAccess Policy)
5. Create a t2.micro AmazonLinux server (AutomationServer) for all automations in order to trigger creating infrastructure, and use bootstrap script in repo. (keep KeyPair, it will be also be used for automated EC2 Servers)
6. Give created role to EC2 before lauching and add bootscript.sh to UserData
7. Launch Automation Server 

> In this part, in bootscript, choose one of the automation option [ bash - bashWithExport - OnlyAnsible - python ]

> Update region and AMI IDs in templates and bash scripts.

***

## Ansible Prerequsites

> Ssh-Agent forwarding 

`ssh-agent bash `

`ssh-add ~/.ssh/keypair.pem `

> https://aws.amazon.com/blogs/apn/getting-started-with-ansible-and-dynamic-amazon-ec2-inventory-management/

> Test: ssh -A ec2-user@IP

> Test: ansible all -a "cat /etc/hostname" -u ec2-user -i hosts

> Run Ansible-Playbook 




