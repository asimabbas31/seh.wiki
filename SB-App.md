The purpose of the document is to design an AWS Architecture for SB PHP based application and database. The document has multiple parts to fulfill the requirements. Moreover I have added the hands-on method to dockerazie the simple PHP based application which is running on Nginx and orchestration with Kubernetets. 
For this implementation i have used the AWS two EC-2 nodes (t2.medium). And for EC2-Nodes configuration deployment I have used the Ansible Playbooks. This document will also cover the application security and monitoring. 

Section 1 : AWS EC-2 Node Creation through Ansible 

Ansible Installation on Ubuntu 

Prerequistie: Python , SSH, PIP, BOTO

ubuntu@ip-172-31-31-214:~$ sudo apt-get update




