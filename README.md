#                          Jenkins
# Jenkins – CI/CD Automation & DevOps Pipelines

This repository provides a complete hands-on guide to Jenkins, covering installation, configuration, sample job creation, and modern CI/CD pipeline implementation. It is designed for beginners to intermediate DevOps learners who want practical, real-world Jenkins experience.

## What we discussed in this file

#### Jenkins installation and initial setup

#### Creating and managing Jenkins jobs

#### Declarative CI/CD pipeline creation using Jenkinsfile

#### Automating build, test, and deployment stages

#### Integrating Jenkins with GitHub

#### DevOps automation best practices with springboot example

# Jenkins Installation
First we need login into the instance  
for that follow the below

### 1: Create and Log in to Your AWS Account
1. Go to [https://aws.amazon.com/](https://aws.amazon.com/). 
2. Click **Create an AWS Account**.
3. Enter your email, password, and billing details.
4. Once logged in, go to **AWS Management Console**.
5. Search for **EC2** → **Launch Instance**.

#### Instance Configuration:
- **Name:** Docker-Setup
- **AMI (OS):** Ubuntu Server 22.04 LTS
- **Instance Type:** t2.micro (Free Tier)
- **Storage:** 8 GB (default)
- **Key Pair:** Create and download `.pem` file
- **Security Group:** Allow ports `22` (SSH) and `8080` (for web app access)
Click **Launch Instance** 


### 2: Connect to EC2 Instance
From your terminal:
```bash
chmod 400 my-key.pem
ssh -i "my-key.pem" ubuntu@<EC2-PUBLIC-IP>
 ```

OR

 connect through **EC2 Instance Connect (Browser-based SSH Connection)**

 You are now inside your AWS EC2 instance.

### Install Java In Ubuntu VM with below commands

```sudo apt-get update
sudo apt-get install default-jre
 ```
### Install Jenkins in Ubuntu VM with below commands
```
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo tee \
  /usr/share/keyrings/jenkins-keyring.asc > /dev/null

 echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
```
``` sudo apt-get update 

sudo apt-get install jenkins

 sudo systemctl status jenkins
```
 
### Access Jenkins Server in browser using below URL

		URL : http://ec2-public-ip:8080/

	Note: Enable 8080 port in security group
 
### Get the initial administrative password 

	``` sudo cat /var/lib/jenkins/secrets/initialAdminPassword
	```

	pwd : { you get the password in that file} 

-> Provide pwd which we have copied to unlock jenkins

-> Select "Install Suggested Plugins" card (it will install those plugins)

-> Create Admin account

### Creating First Job in Jenkins 

1) Goto Jenkins Dashboard

2) Click on New Item

		-> Enter Item Name (Job Name)
		-> Select Free Style Project & Click OK
		-> Enter some description
		-> Click on 'Build' tab
		-> Click on 'Add Build Step' and select 'Execute Shell'

3) Enter below shellscript

```touch shimbu.txt
echo "Hello Guys, Welcome to Jenkins sample job creation" >> shimbu.txt
echo "Done..!!"
```

4) Apply and Save

Note: With above steps we have created JENKINS Job

5) Click on 'Build Now' to start Job execution

6) Click on 'Build Number' and then click on 'Console Ouput' to see job execution details.


=> Jenkins Home Directory in EC2 : /var/lib/jenkins/workspace/

		``` cd /var/lib/jenkins/workspace/ ```

7) Go to Jenkins home directory and check for the job name --> check the file created inside the job




Contributions, suggestions, and improvements are always welcome.
Feel free to fork this repository and raise a pull request.

⭐ If You Find This Useful

Give this repository a star ⭐ to support and motivate further enhancements!

