**SonarQube Setup and Code Analysis Documentation**

This documentation explains how to:
Deploy SonarQube on an AWS EC2 Instance
Connect and analyze Java and JavaScript projects
View code quality, bugs, vulnerabilities, and quality gates in the SonarQube dashboard.

**Step 1:** 
Log in to your AWS account and open the EC2 Dashboard.
Click Launch Instance.
Configure the instance as follows:
Name: SonarQube-Server
AMI: Ubuntu (22.04 or later)
Instance Type: t3.medium (2 vCPU, 4 GB RAM)
Key Pair: Select an existing one or create a new key pair.
Security Group: Add a new inbound rule:
Type: Custom TCP Rule
Port Range: 9000
Source: 0.0.0.0/0 (for testing)
Launch the instance.
 
<img width="1918" height="867" alt="Image" src="https://github.com/user-attachments/assets/2c739f06-9a03-4561-b601-e906a9b32d44" />

<img width="1918" height="800" alt="Image" src="https://github.com/user-attachments/assets/fbeb7061-a3a5-42e3-90c2-974f52f725bf" />

<img width="1918" height="795" alt="Image" src="https://github.com/user-attachments/assets/96d042df-caf4-4297-aa04-df80a55d4993" />

<img width="1918" height="793" alt="Image" src="https://github.com/user-attachments/assets/cde6c10d-9554-4381-ae90-59f9ee53a0ad" />

**Step 2:** Connect to EC2 Instance
Copy the SSH command from the AWS console and connect:

<img width="1475" height="375" alt="Image" src="https://github.com/user-attachments/assets/add37150-1b86-4bda-a953-b6cc4414479f" />
 
**Step 3:** Install Java and Maven
Update packages and install Java + Maven:
sudo apt update -y
sudo apt install openjdk-17-jdk maven -y
java -version
mvn -version

<img width="1481" height="387" alt="Image" src="https://github.com/user-attachments/assets/f685d53e-b626-48e2-bae2-ed9a8ec75c96" />
 
**Step 4:** Clone Java Application from GitHub
Clone your Maven-based Java project:
git clone <your-java-repo-url>
cd <your-java-project-folder>

<img width="1305" height="513" alt="Image" src="https://github.com/user-attachments/assets/c39144a7-9fca-447e-935e-b22678616e28" />

<img width="1490" height="477" alt="Image" src="https://github.com/user-attachments/assets/72d5efc9-5152-4376-bebc-58db52ccb6b8" />

**Step 5:** Install and Configure SonarQube
Install Dependencies:  sudo apt install wget unzip -y

<img width="1485" height="758" alt="Image" src="https://github.com/user-attachments/assets/96f48317-9cdb-4756-8eff-9cfa9e5ff850" />

Download SonarQube
sudo wget https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-10.6.0.92116.zip

<img width="1477" height="447" alt="Image" src="https://github.com/user-attachments/assets/a99c3e11-aedb-4169-be1c-98dba3aa0ec8" />

unzip SonarQube and move it to the opt file and  give the permissions
sudo unzip sonarqube-10.6.0.92116.zip
sudo mv sonarqube-10.6.0.92116 sonarqube
sudo chown -R sonar:sonar /opt/sonarqube

<img width="1476" height="350" alt="Image" src="https://github.com/user-attachments/assets/cc773f8d-2812-4a6e-97a5-3d282e30a51e" />

<img width="1482" height="367" alt="Image" src="https://github.com/user-attachments/assets/7d264458-3a62-42f0-8834-06dd5fe5c6aa" />

**Step 6:** Now configure the SonarQube--in the /opt/sonarqube/conf/sonar.properties *  --uncomment the host and port number 
   sonar.web.host=0.0.0.0
   sonar.web.port=9000

<img width="1475" height="662" alt="Image" src="https://github.com/user-attachments/assets/65716183-f74c-4ab7-a595-8b9b95d40a5d" />

**Step 7:** Start SonarQube Service
cd /opt/sonarqube/bin/linux-x86-64
./sonar.sh start
./sonar.sh status

<img width="1481" height="330" alt="Image" src="https://github.com/user-attachments/assets/00a0eac6-bca8-4605-82ee-a95e7ffdebac" />

**Step 8:** Access SonarQube Dashboard
Open browser: http://<ec2-public-ip>:9000
Default Credentials:
Username: admin
Password: admin

<img width="1912" height="797" alt="Image" src="https://github.com/user-attachments/assets/b45f3047-bcda-4160-bc29-79bb376309c0" />

Then we get the sonar dashboad and go to administration--in that select security and click on users

<img width="1900" height="426" alt="Image" src="https://github.com/user-attachments/assets/2389e1a6-5917-43e6-bb6b-8cc688143fa3" />

 **Step 9:** Generate Authentication Token
 Go to Administration → Security → Users.
 Click Generate Token and copy it — you’ll use it for Maven or CLI connection

<img width="1311" height="660" alt="Image" src="https://github.com/user-attachments/assets/c7251c17-cef0-48ca-90d0-3ac86dddb99a" />

<img width="1482" height="766" alt="Image" src="https://github.com/user-attachments/assets/cc749438-5607-44ea-a66f-12302be6ba96" />

<img width="1302" height="390" alt="Image" src="https://github.com/user-attachments/assets/687ea232-4467-4acd-9eac-793410e1c559" />

**Step 10:** Verify Java Analysis in Dashboard
Refresh the SonarQube dashboard.
Go to Projects — your Java project will appear.
✅ Quality Gate Passed

<img width="1916" height="852" alt="Image" src="https://github.com/user-attachments/assets/7f9871b6-9464-459f-aa51-6f779a9dbab7" />

<img width="1918" height="915" alt="Image" src="https://github.com/user-attachments/assets/54bd7fa8-f903-4137-8f09-74e8f70e4ec8" />

 **Analyze JavaScript Application**

 **Step 1:** Clone JavaScript Repository
 git clone <your-js-repo-url>
 cd <your-js-project-folder>

<img width="1295" height="717" alt="Image" src="https://github.com/user-attachments/assets/1c626d58-eef1-474d-ac2c-f15ddbef43a3" />

<img width="1481" height="763" alt="Image" src="https://github.com/user-attachments/assets/ed387e75-6d3c-4525-9658-49df18663a95" />

 **Step 2:** Install Node.js and NPM
 Then it Automatically installs the nodejs
 sudo apt install npm -y
 node -v
 npm -v

<img width="1482" height="748" alt="Image" src="https://github.com/user-attachments/assets/9b821c10-37c5-4bcb-8c38-c37454baadd7" />

**Step 3:** Add Sonar Configuration to JS Project
Create sonar-project.properties in the project root:
Add:
sonar.projectKey=CurrencyConverter
sonar.projectName=Currency Converter Java App
sonar.projectVersion=1.0
sonar.sources=src
sonar.language=java
sonar.java.binaries=target/classes
sonar.host.url=http://<sonarqube-server-ip>:9000
sonar.login=<your-generated-token>

<img width="1491" height="761" alt="Image" src="https://github.com/user-attachments/assets/916914e5-f8b8-4863-92b2-400638e234b3" />

**Step 4:** Run Sonar Analysis for JS
mvn clean install
sonar-scanner

<img width="1487" height="215" alt="Image" src="https://github.com/user-attachments/assets/0b8ab67b-7120-496f-8b33-9dc8d88d3ac9" />

<img width="1471" height="757" alt="Image" src="https://github.com/user-attachments/assets/03e4213a-b5ee-4115-b92f-2d69f635f7a5" />

**Step 5:** Verify JS Analysis in Sonar Dashboard
Refresh the dashboard.
You’ll now see two projects: Java and JS.
Click on the JS project → view metrics, bugs, code smells, etc.
✅ Quality Gate Passed

<img width="1918" height="916" alt="Image" src="https://github.com/user-attachments/assets/4b9e4c0d-0646-4b5a-aa92-4e9e0c98c797" />

**Step 6:** Quality gate is passed

<img width="1918" height="906" alt="Image" src="https://github.com/user-attachments/assets/41e5683d-c316-4312-9520-9f2d1f194192" />
 


