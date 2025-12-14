### Deploy My_Own static website
## Indroduction:
 In this project we learn about how to deploy static website on Amazon-Linux Ec2 instatnce using a
 webserver like Apache(httpd) and Nginx.

## Features
* Host static HTML files on an Amazon Linux EC2 instance
* Publicly accessible via the instance’s public IP
* Secure access with Security Groups
* Lightweight and cost-effective hosting

 ## Prerequisites
* AWS account
* Luanch Amazon-linux Ec2 instance
* Puplic and Private key with .pem extention
* Security groups which allows HTTP(80) and SSh(22) ports.


## Steps to deploy website
1. Launch EC2 Instance-
![](./pictures/S1.png)

2. Connect to EC2-
![](./pictures/S2.png)
 
3. Update Packages and Install Nginx Web Server-
![](./pictures/S3.png)

4. Start & Enable Nginx and check the status of webserver-
![](./pictures/S4.png)

5. Go to your folder and open file with vim editor
![](./pictures/S5.png)

6. Write your simple html code-
![](./pictures/S6.png)
![](./pictures/S7.png)

7. Test Website(Open browser and visit with Public IP address)
 ![](./pictures/S8.png)

8. See your website in browser
![](./pictures/S10.png)

## Summary
 This project shows how to deploy a static website on an Amazon Linux EC2 instance using Apache (httpd).
 It covers how to launch an EC2 instance, installing a web server, uploading website files, and accessing the site
 via the public IP.
 Simple, fast, and cost-effective static hosting on AWS.
 