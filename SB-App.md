The purpose of the document is to design an AWS Architecture for SB PHP based application and database. The document has multiple parts to fulfill the requirements. Moreover I have added the hands-on method to dockerazie the simple PHP based application which is running on Nginx and orchestration with Kubernetets. 
For this implementation i have used the AWS two EC-2 nodes (t2.medium). And for EC2-Nodes configuration deployment I have used the Ansible Playbooks. This document will also cover the application security and monitoring. 

**Section 1 : AWS EC-2 Node Creation through Ansible **

Install Ansible based on the OS of the machine from which you plan to execute the script. 

**Installation guide **

Ansible Installation on Ubuntu 

Prerequistie: Python , SSH, PIP, BOTO

ubuntu@ip-172-31-31-214:~$ sudo apt-get update

ubuntu@ip-172-31-31-214:~$ sudo apt-get install -y python-pip

ubuntu@ip-172-31-31-214:~$ sudo apt-get install -y ansible

ubuntu@ip-172-31-31-214:/etc/ansible$ ansible --version
ansible 2.5.1
  config file = /etc/ansible/ansible.cfg
  configured module search path = [u'/home/ubuntu/.ansible/plugins/modules', u'/usr/share/ansible/plugins/modules']
  ansible python module location = /usr/lib/python2.7/dist-packages/ansible
  executable location = /usr/bin/ansible
  python version = 2.7.15rc1 (default, Nov 12 2018, 14:31:15) [GCC 7.3.0]



Playbook — decides which role is for which target machine

**Now Lets Move to the Ansible AWS Provision **
This tutorial explains how to manually provision an AWS EC2 virtual machine using Ansible.

The best way to get started is to install Ansible and run playbooks manually on your local machine to provision a VM.  

Set AWS credentials as environment variables or you can copy it on some and use the source command set variables. 

Prepare Ansible Playbook

Ansible uses a folder structure that looks like this:

ubuntu@ip-172-31-31-214:/etc/ansible# ls

ansible.cfg  asim-ssh.pem  ec2_prov_playbook.retry  ec2_prov_playbook.yml  hosts  inventory  variables.yml

ansible.cfg 
[ansible.cfg](https://github.com/asimabbas31/seh/blob/master/ansible.cfg)
ec2_prov_playbook.yml 
[ec2_prov_playbook.yml](https://github.com/asimabbas31/seh/blob/master/ec2_prov_playbook.yml)






