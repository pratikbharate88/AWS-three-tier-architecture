# Three-Tier-Application Project

##  1. What is 3-tier Architecture?

#### A 3-Tier architecture structured setup for deploying we applictions where the application is divided into three logical layers:

* **Presentation Tier** : User interface typically serverd by web srever like Nginx or Apache.

* **Application Tier** : Backend logic that handeles requets from users, often hosted on an application srever like Tomcat.

* **Database Tier** : Database where the data stored and retrieved.

### Architecture Diagram :

![](./Images/Architecture.png)


#### This architecture is secure and scalable because each tier can be managed independently, and the private subnets prevent unauthorized access to sensitive resources like the database.


## Prerequisites : 

1. AWS Account

2. Basic knowledge of AWS services like EC2, RDS, and VPC




## 2. AWS Environment Setup

## Step 1. Log into AWS

* Use your AWS login credentials to access the AWS management console.

## Step 2. Create a VPC

* Go to VPC Service and create a new VPC
* Name it 3-tier-vpc and allocate CIDR range eg. 10.0.0.0/16.

![](./Images/vpc.png)

## Step 3. Create Subnets

* Inside the VPC, create three subnets :

    * Public Subnet : Named Public-sub , e.g, 10.0.1.0/24.

    * Private Subnet 1 : Named Private-sub1, e.g, 10.0.2.0/24.

    * Pivate Subnet 2 : Named Private-sub2 , e.g, 10.0.3.0/24.


![](./Images/new-subnet.png)


## Step 4. Configure the Public Subnet

* Enable auto-assign public IP for the public subnet to allow it to access the internet.

![](./Images/assign.png)

## Step 5. Attach the Internet Gateway

* Create an Internet Gateway(IGW) and attach it to your VPC.

* Update the main Route Table to route internet traffic (0.0.0.0/0) through the IGW

![](./Images/IGW.png)

## Step 6. Create a NAT Gateway

* Launch a NAT Gateway in the public subnet to allow resources in private subnet to access internet.


![](./Images/NAT.png)

## Step 7. Configure Route Tables 

* Create a private Route Table for the two private subnets

![](./Images/new-RT.png)

* Associate the NAT Gateway the route table to outgoing traffic from private subnet through the NAT Gateway.


![](./Images/edit-route.png)

![](./Images/edit-RT.png)

![](./Images/new-sub-assocation.png)

![](./Images/save-association.png)





## 2. Create Security Groups

## Step 8. Create a Security group for RDS

* Allow inbound traffic for :

    * MySQL (port 3306)

    * SSH (port 22)

![](./Images/RDS.png)    

## Step 9. Create a security group for Instances

* Jump Server Security Group : Allow Inbound traffic for :

    * HTTP (port 80)

    * SSH (port 22)


![](./Images/jump-server-sg.png)

* Application Server Security Group : Allow Inbound traffic for :

    * Tomcat (port 8080)

    * SSH (port 22)


![](./Images/App-srever.png)

* Database Server Security Group : Allow Inbound traffic for :

    * MySQL (port 3306)

    * SSH (port 22)


![](./Images/db-server-sg.png)    


## 4. Deploy AWS Resources

## Step 10. Create an RDS Instance

* Launch an RDS (Relational Database Service) Instance attach the RDS Security Group, and specify the database name, username and password.

## Step 11. Launch EC2 Instances 

* Jump Server (Public Subnet)

    * Asssign it an Public IP

    * Install and configure nginx to route traffic to the application server.


* Application Server (Private Subnet 1):

    * Install Java and Tomacat

    * Deploy the web Application (student.war)


* Database Server (Private Subnet 2):

    * Install MariaDB and configure the database


![](./Images/instance.png)

## 5. Configure Jump Server


## Step 12. Install Nginx


* SHH into Jump server and install Nginx :

```bash
Sudo yum install nginx -y
```


![](./Images/nginx.png)

* Edit the nginx configuration file to route traffic to the Application Server 

* Add the following under the

location/ block :


```bash
vim/etc/nginx/nginx.conf
```


```bash
location / {
 proxy_pass http://<Private-IP-of-Application-Server>:8080/student/;
 }
```

![](./Images/location.png)

* Restart Nginx 

```bash
sudo systemctl restart nginx
```

## 6. Configure Application Server

## Step 13. Install Java and Tomcat

## Install Java


1. SSH into the Application Server

* Ues your terminal and connect to the Application server via SSH

* Example
```
ssh -i your-key.pem ec2-user@<Application-server-ip>
```

2. Install Java

* Use following command

```
sudo yum install java -y
```

3. Install Tomacat

    * Download binary disrtribution using the curl command.

    ```
    curl -O https://dlcdn.apache.org/tomcat/tomcat-9/v9.0.98/bin/apache-tomcat-9.0.98.tar.gz
    ```

* Ensure the URL is correct and matches the desired tomcat version.


![](./Images/Screenshot%202025-08-30%20153743.png)


2. Extract Tomacat

* Extract the .tar.gz file

    ```
     tar -xvf apache-tomcat-9.0.98.tar.gz
    ```
* By default the extracted folder name is apache-tomcat-9.0.98 move this folder to /usr/local or directory of your choice for consistency.

    ```
     sudo mv apache-tomcat-9.0.98 /usr/local/tomcat
    ```

## Step 14 : Deploy the Application

### Download Student.war and MySQL Connector

1. Download the application (Student.war)

- The student.war file contains your Appliction code in deployable format

- Run

```bash

curl -O https://s3-us-west-2.amazonaws.com/studentapi-cit/student.
 war
``` 

![](./Images/cmd.png)

2. Download the MySQL Connector

- The MySQL connector (mysql-connector.jar ) allows Java applications to 
connect to MySQL databases.
 
- Run

```bash
curl -O https://s3-us-west-2.amazonaws.com/studentapi-cit/mysql-connector.jar
```

![](./Images/connector-new.png)

3. Place the MySQL Connector in the lib Directory

- Copy the mysql-connector.jar file to the lib directory of Tomacat.

```bash
sudo cp mysql-connector.jar /usr/local/tomcat/lib/
```

4. Deploy the Application

- Place the student.war file in the webapps directory of tomacat.

```bash
 sudo cp student.war /usr/local/tomcat/webapps/
 ```


## Step 15 : Configure Database Connection

1. Edit context.xml File.

- Open the context.xml file in the text editor.

```bash
sudo vim /usr/local/tomcat/conf/context.xml
```

2. Add Database Connection Details :

- Add the following code inside the **context** tag.

```javascript
<Resource name="jdbc/TestDB" auth="Container"
 type="javax.sql.DataSource"
 maxTotal="500" maxIdle="30" maxWaitMillis="1000"
 username="admin" password="redhat123!"
 driverClassName="com.mysql.jdbc.Driver"
 url="jdbc:mysql://RDSENDPOINT3306/studentapp?useUnic
 ode=yes&characterEncoding=utf8"/>
 ```

- Replace **RDS-Endpoint** with the actual Endpoint of RDS Instance.

- Save and Exit the File.


![](./Images/last.png)

## Step 16 : Start Tomcat :

1. Start Tomacat

- Navigate to the **bin** Directory of Tomcat.

```bash
cd /usr/local/tomcat/bin
```

- Start Tomcat Using :

```bash
 ./catalina.sh start
 ```

![](./Images/start.png)

- Tomcat will now deploy the student.war application. Check the logs ensure everything works :

```bash
tail -f ../logs/catalina.out
```


## Step 17 : Install MariaDB

1. SSH into the Database Server

- Connect to your Database Server

```bash
ssh -i your-key.pem ec2-user@<Database-Server-IP>
```

2. Install MariaDB

```bash
sudo yum install mariadb105 -y
```


![](./Images/mariadb.png)

## Step 18 : Configure the Database : 

1. Connect to RDS

- Use the MySQL Client to connect to the RDS database

```bash
mysql -h <RDS-Endpoint> -u admin -p
```

- Enter the passsword when prompted.


![](./Images/database.png)

2. Create the database and tables :

- Run the following SQL Commands : 

```SQL
CREATE DATABASE studentapp;
 USE studentapp;
 CREATE TABLE students (
 student_id INT NOT NULL AUTO_INCREMENT,
 student_name VARCHAR(100) NOT NULL,
 student_addr VARCHAR(100) NOT NULL,
 student_age VARCHAR(3) NOT NULL,
 student_qual VARCHAR(20) NOT NULL,
 student_percent VARCHAR(10) NOT NULL,
 student_year_passed VARCHAR(10) NOT NULL,
 PRIMARY KEY (student_id)
 );
```


- This creates the database and tables required for the application.


![](./Images/table.png)


## Step 19 : Test the Application : 

1. Access the Application : 

- open your browser and enter the public IP of the **Jump Server** .

- Nginx (Configured as a reverse proxy server) will route traffic to the Application Server.


2. Verify : 

- Check if the Application loads correctly.

- Test database interactions by using application functionality. 


## Output :

![](./Images/output-1.png)


![](./Images/output-2.png)





## Clean up


In order to clean up your AWS resources, you should delete them in a specific order to avoid dependency issues. The general principle is to remove resources that depend on other resources first, and then delete the foundational components. Here is the correct cleanup order:

### 1. Terminate EC2 Instances
Begin by terminating any EC2 instances you have running. This is the first step because instances are often the most resource-intensive and you want to stop any charges associated with them as soon as possible. Navigate to the EC2 dashboard, select your instances, and choose 'Terminate instance' from the 'Instance state' dropdown menu.



### 2. Delete NAT Gateways
After releasing EIPs, you can delete any NAT Gateways you created. NAT Gateways require an EIP, so the EIP must be released first. In the VPC dashboard, navigate to 'NAT Gateways', select them, and click 'Delete NAT gateway'.

### 3. Release Elastic IPs (EIPs)
Next, you need to release any Elastic IP addresses that are not associated with a running instance. Unattached EIPs can still incur charges. Go to the VPC dashboard, find 'Elastic IPs', select any unassociated EIPs, and choose 'Release Elastic IP addresses' from the 'Actions' dropdown.



### 4. Delete Route Tables
The next step is to delete the route tables. Before you can delete them, you must first disassociate any subnets that are explicitly associated with them. Navigate to 'Route Tables' in the VPC dashboard, select a route table, go to the 'Subnet associations' tab, and click 'Edit subnet associations' to uncheck all subnets. Once subnets are disassociated, you can select the route tables and click 'Delete' from the 'Actions' dropdown.

### 5. Detach and Delete Internet Gateway
Once the route tables are no longer in use, you can detach and delete the Internet Gateway (IGW). An IGW must be detached from the VPC before it can be deleted. Go to 'Internet Gateways' in the VPC dashboard, select the IGW, choose 'Detach from VPC' from the 'Actions' dropdown, and then, after it is detached, select it again and click 'Delete internet gateway'.

### 6. Delete VPC
Finally, you can delete the VPC itself. Deleting the VPC will also automatically delete all associated subnets, security groups, and network ACLs that were created as part of the VPC. This is why it is the final step—it clears out all remaining components. Navigate to 'Your VPCs' in the VPC dashboard, select the VPC, and click 'Delete VPC' from the 'Actions' dropdown.




## Summary : 

By following these steps, you have now set up a basic 3-tier architecture on AWS. This setup segregates the web, application, and database layers, promoting better management, security, and scalability. Make sure to explore AWS documentation and best practices to optimize and secure your setup further.







