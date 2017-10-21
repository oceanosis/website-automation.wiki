Welcome to the website-automation wiki!

1	Create repository on GitHub

2	Create folders on repo as WebSite (Php Codes) and Development-Infrastructure (CF and Ans templates)

3	Put CloudFormation templates, Bootstrap and AWS Creation Scripts and WebSite on GitHub Repos

4	Create a t2.micro server for Ansible Automation in order to trigger creating infrastructure via CloudFormation

4.1	Create userdata script by using bash

4.1.1	install aws-cli, pip, ansible and git apps 

4.1.2	Git clone ansible and cloudformation folders

4.4	Give necessary role to EC2 for creating environment

4.5	Run ansible command as required by using CloudFormation stack templates

5	ınstall apache on web-servers with ansible

6	git clone website and tar website and deploy on websites

7	check whether website is on-line
