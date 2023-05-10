# What Is Virtualization?
Popularized by VMWare in 1999, virtualization allows users to virtualize a traditional computer with all its resources. Modern virtualization can create desktops, servers, and applications.  
![1](https://www.joe0.com/wp-content/uploads/2017/06/word-image-2.png)

# Virtualization and the Amazon IaaS Cloud Service Model
IaaS stands for Infrastructure as a Service. AWS provides IaaS in the form of EC2 (Elastic Compute Cloud). It provides virtual servers based on the Xen hypervisor.
![b](https://www.joe0.com/wp-content/uploads/2017/06/word-image-3-768x330.png)
The diagram shows the architecture of of EC2 host virtualization. The hypervisor acts as a virtual machine manager that sits on top of the host system where all of the VMs run on.

Amazon Machine Image (AMI) is responsible for creating on-demand virtual machines within the Amazon EC Cloud. 
![c](https://www.joe0.com/wp-content/uploads/2017/06/word-image-4-768x386.png)

![d](https://www.joe0.com/wp-content/uploads/2017/06/word-image-5.png)
The Above diagram shows the high-level architecture of Amazon EC2 and the relation of EC2 instances to availability zones in v arious regions. EC2 instances use storage through Ephemeral (temporary) or Elastic Block Storage snapshots that are stored in Amazon S3. 

Source:
https://www.joe0.com/2017/06/11/importance-of-virtualization-in-the-amazon-ec2-cloud/