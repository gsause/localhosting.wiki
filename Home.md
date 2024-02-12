Set up a local environment with AlmaLinux machine as the server with multiple websites, reverse proxy, forward proxy, and load balancing, follow these steps:

# Apache Server Setup for multiple website hosting:

**1. Install Apache HTTP Server (httpd):**
- sudo dnf install httpd

**2. Create Virtual Hosts for Multiple Websites:**
Create configuration files for each virtual host under /etc/httpd/conf.d/ directory.
- /etc/httpd/conf.d/site1.conf
![image](https://github.com/dracarys20/localhosting/assets/56256359/b701de28-6ea7-4b51-931a-9fa3a5b501be)

- /etc/httpd/conf.d/site2.conf
![image](https://github.com/dracarys20/localhosting/assets/56256359/169f1212-48f2-496e-ac3c-641ff3cc56d7)

**3. Create directories for website files:**

**3.1 Make directory under /var/www/html/ directory.**
- sudo mkdir /var/www/site1
- sudo mkdir /var/www/site2 

**3.2 Set permissions**
- sudo chown -R apache:apache /var/www/site1
- sudo chown -R apache:apache /var/www/site2

**3.3 Create an _index.html_ for both site1 and site2**
- echo "WELcum to SITE1 bugga" > /var/www/site1/index.html
- echo "WELcum to SITE2 bugga" > /var/www/site1/index.html

**4. Add servers in hosts file**
![image](https://github.com/dracarys20/localhosting/assets/56256359/e9495fdf-a95d-4d58-aa69-ca48172281cd)

**5.Enable and start Apache modules:**
- sudo systemctl enable httpd
- sudo systemctl start httpd 

**6. Verify it using curl**
![image](https://github.com/dracarys20/localhosting/assets/56256359/8e09c9d8-a9a4-49c8-876c-41a5b18e6f22)

## Apache Server Setup for reverse proxy:

**1. Configure Reverse Proxy:**
Create a virtual host configuration file for proxy
![image](https://github.com/dracarys20/localhosting/assets/56256359/2bc84ad4-e6f5-4bda-b078-e545cd33fa8a)

**2. Add rp.local to /etc/hosts**
![image](https://github.com/dracarys20/localhosting/assets/56256359/e9495fdf-a95d-4d58-aa69-ca48172281cd)

**3. Restart httpd and verify it using curl**
- sudo systemctl start httpd

![image](https://github.com/dracarys20/localhosting/assets/56256359/0852551b-19e4-4f53-953e-d29de221d923)


## Apache Server Setup for load balancer:

**1. Configure Load Balancer**
 
![image](https://github.com/dracarys20/localhosting/assets/56256359/aaeff158-7f0d-4039-b77e-64d54113d285)

<_Proxy balancer://mycluster_> defines a load balancer named mycluster with two backend members: site1.local and site2.local

**2. Add rp.local to /etc/hosts**
![image](https://github.com/dracarys20/localhosting/assets/56256359/d4cf204d-20e3-4c59-a331-4be56a663e06)

**3. Restart httpd and verify it using curl**
- sudo systemctl start httpd

![image](https://github.com/dracarys20/localhosting/assets/56256359/2b537985-1bf1-4210-86da-34c6c6857a75)


## Apache Server Setup for forward proxy:

**1. Configure forward proxy**
![image](https://github.com/dracarys20/localhosting/assets/56256359/ce2fab1d-a770-441f-9b3e-7cc1714e8fce)

**2. Add fp.local to /etc/hosts**
![image](https://github.com/dracarys20/localhosting/assets/56256359/149f020d-f73b-4936-be6f-74e846dee730)

**3. Restart httpd and verify it using curl**
- sudo systemctl start httpd
![image](https://github.com/dracarys20/localhosting/assets/56256359/8cc3993f-d379-4c10-bb35-120aa3fb6f22)


# Nginx Server Setup for multiple website hosting:

**1. Install Apache HTTP Server (httpd):**
- sudo dnf install nginx

**2. Create Virtual Hosts for Multiple Websites:**
Create configuration files for each virtual host under /etc/nginx/conf.d/ directory.
- /etc/nginx/conf.d/site1.conf

- /etc/httpd/conf.d/site2.conf

