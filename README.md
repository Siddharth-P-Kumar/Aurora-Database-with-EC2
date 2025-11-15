<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Aurora Database with EC2

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-databases-aurora)

**Author:** siddharthpk nextwork  
**Email:** siddharthpknextwork@gmail.com

---

## Connect a Web App to Amazon Aurora

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/aws-databases-aurora_44443546)

---

## Introducing Today's Project!

### What is Amazon Aurora?

Amazon Aurora is a managed database service that's fast and reliable. It's useful because it scales easily and reduces the need for manual database management.


### How I used Amazon Aurora in this project

In today's project, I used Amazon Aurora to set up a reliable, scalable database and connected it to an EC2 instance for data storage and access.


### One thing I didn't expect in this project was...

One thing I didn't expect in this project was how important security settings, like security groups and IAM roles, are when connecting Aurora to EC2.


### This project took me...

This project took me a 1 hour to complete, including setting up the Aurora database, launching the EC2 instance, configuring security, and testing the connection.

---

## In the first part of my project...

### Creating an Aurora Cluster

A relational database is a type of database that organizes data into tables, which are collections of rows and columns. Kind of like a spreadhsheet! We call it "relational" because the rows relate to the columns and vice-versa.

Aurora is a good choice when you need high performance, scalability, and availability for relational databases, with full compatibility for MySQL or PostgreSQL.

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/aws-databases-aurora_44443546)

---

## Halfway through I stopped!

I stopped creating my Aurora database because, to run and interact with it, we need a compute environment—so we use a virtual machine like an EC2 instance to connect to and manage the database.

### Features of my EC2 instance

I created a new key pair for my EC2 instance because it’s required to securely SSH into the instance later for access and management.

When I created my EC2 instance, I took particular note of the public IPv4 DNS because it’s needed to connect to the instance via SSH or a web browser.

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/aws-databases-aurora_91b9fd1g)

---

## Then I could finish setting up my database

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/aws-databases-aurora_1fddb0b5)

Aurora Database uses clusters because they provide high availability, scalability, and fault tolerance by managing multiple database instances within a single cluster.


---

---
