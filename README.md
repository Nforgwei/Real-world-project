# Real-world-project


      PROJECT PHASES
      ================


      PHASE 1: — Infrastructure Setup (8 EC2 servers)

     You’ll deploy the entire pipeline on AWS EC2.
     These 8 servers will represent your DevOps ecosystem.

     Server Name	       OS             purpose           ports to open
     ================================================================ 

 Jenkins-mvn-ansible     Amazon linux2    CI/CD, build      22,8080,9100
                                          & deploy auto

 sonarqube             Ubuntu 20.04    Code quality & 

                                     vulnerability scan    22, 9000, 9100



 nexus              Amazon Linux 2        Artifact repository    22, 8081, 9100 


dev-env            Amazon Linux 2       App deployment (DEV)     22, 8080, 9100, 9997

stage-env          Amazon Linux 2        App deployment (STAGE)       22, 8080, 9100, 999 

prod-env          Amazon Linux 2        App deployment (PROD)        22, 8080, 9100, 9997

prometheus          Ubuntu 20.04            Monitoring                 22, 9090


grafana          Ubuntu 20.04            Visualization                 22, 3000 


 
(Optional) splunk    Amazon Linux 2        Centralized logging       22, 8000, 9100, 9997


⚙️ PHASE 2 — Install & Configure Core Tools

          Each server has an automated installation script in the repo.
          You can run these via user data or manually through SSH.
      🧩 Jenkins/Maven/Ansible server

      # Clone the repo

        git clone https://github.com/Nforgwei/realworld-cicd-pipeline-project.git
        cd realworld-cicd-pipeline-project

      # Run installation script (if using user-data, paste it there)
      curl -s https://raw.githubusercontent.com/awanmbandi/realworld-cicd-pipeline-project/maven-nexus-sonarqube-jenkins-install/jenkins-install.sh | bash


Access Jenkins: http://<jenkins-public-ip>:8080

Unlock with:
sudo cat /var/lib/jenkins/secrets/initialAdminPassword

Install suggested plugins

Create admin user

You’ll also install Maven, Git, and Ansible (already part of the script).

🧠 SonarQube Server:

  curl -s https://raw.githubusercontent.com/awanmbandi/realworld-cicd-pipeline-project/maven-nexus-sonarqube-jenkins-install/sonarqube-install.sh | bash

  Access: http://<sonarqube-ip>:9000

Login: admin / admin → Change password

Create a token in My Account → Security for Jenkins.


Nexus Repository Manager:

curl -s https://raw.githubusercontent.com/awanmbandi/realworld-cicd-pipeline-project/maven-nexus-sonarqube-jenkins-install/nexus-install.sh | bash


Access: http://<nexus-ip>:8081

Get admin password:
sudo cat /opt/nexus/sonatype-work/nexus3/admin.password

Set new password to admin

Create repositories:

maven-project-releases

maven-project-snapshots

maven-project-central

maven-project-group (group all)


🖥️ Dev / Stage / Prod (Tomcat & Ansible Access)

Use this user-data or script:


#!/bin/bash
sudo su
amazon-linux-extras install tomcat8.5 -y
systemctl enable tomcat
systemctl start tomcat
useradd ansibleadmin
echo ansibleadmin | passwd ansibleadmin --stdin
sed -i 's/PasswordAuthentication no/PasswordAuthentication yes/g' /etc/ssh/sshd_config
systemctl restart sshd
echo "ansibleadmin ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers

After setup, verify:

http://<dev|stage|prod-ip>:8080

🧭 PHASE 3 — Monitoring Setup (Prometheus & Grafana)
Prometheus


git clone https://github.com/Nforgwei/realworld-cicd-pipeline-project.git
cd realworld-cicd-pipeline-project
git checkout prometheus-and-grafana
./install-prometheus.sh

Edit config:


sudo vi /etc/prometheus/prometheus.yml


Add all node exporter targets:

- targets: [
  'localhost:9090',
  'jenkins-maven-ansible-ip:9100',
  'nexus-ip:9100',
  'sonarqube-ip:9100',
  'dev-ip:9100',
  'stage-ip:9100',
  'prod-ip:9100'
]


Grafana

git clone https://github.com/Nforgwei/realworld-cicd-pipeline-project.git
cd realworld-cicd-pipeline-project
git checkout prometheus-and-grafana
./install-grafana.sh

Access: http://<grafana-ip>:3000

Login: admin/admin

Add Data Source → Prometheus → URL: http://<prometheus-ip>:9090

Import dashboard 1860 (Node Exporter Full).


📊 PHASE 4 — Node Exporters

Install node exporter on all servers:

git clone https://github.com/Nforgwei/realworld-cicd-pipeline-project.git
cd realworld-cicd-pipeline-project
git checkout prometheus-and-grafana
./install-node-exporter.sh


Confirm it’s active:

systemctl status node_exporter
curl http://localhost:9100/metrics


💬 PHASE 5 — Slack Integration

Join the workspace from the guide:
Slack Invite Link
Create channel
#<yourname>-jenkins-cicd-pipeline-alerts

Add Jenkins integration → Get token

In Jenkins:

Go to Manage Jenkins → Credentials → Global → Add Credentials

Kind: Secret text

ID: Slack-Token

Update your Jenkinsfile to use your channel and token.


🧰 PHASE 6 — Jenkins Configuration
1️⃣ Install plugins

SonarQube Scanner

Maven Integration

Nexus Artifact Uploader

Slack Notification

Build Timestamp

2️⃣ Global Tool Configuration

JDK 11:
URL: https://download.java.net/java/GA/jdk11/13/GPL/openjdk-11.0.1_linux-x64_bin.tar.gz

Maven:
localMaven

SonarQube Scanner

Git



3️⃣ Credentials in Jenkins
ID	                        Type	               Description
SonarQube-Token	         Secret text	         Token from SonarQube
Slack-Token	            Secret text	             Slack integration token
Nexus-Credential	   Username/password	     admin / admin
Ansible-Credential	Username/password	         ansibleadmin / ansibleadmin




🧩 PHASE 7 — Pipeline Configuration

In Jenkins:

Create New Item → Pipeline → Pipeline script from SCM

SCM: Git

Repo URL:
https://github.com/Nforgwei/realworld-cicd-pipeline-project.git

Branch: main

Script Path: Jenkinsfile

Enable GitHub hook trigger for GITScm polling

Your pipeline will now:

Checkout Code from GitHub

Compile & Build using Maven

Run Unit Tests

SonarQube Analysis

SonarQube Quality Gate

Upload Artifact to Nexus

Deploy via Ansible to Dev, Stage, Prod

Send Feedback to Slack



🧾 PHASE 8 — Test the Full CI/CD Flow
Steps:

Push a code change → GitHub webhook triggers Jenkins.

Jenkins runs pipeline:

✅ Build passes → SonarQube scan → Quality Gate check.

✅ Upload artifact to Nexus.

✅ Deploys WAR to Tomcat in Dev → Stage → Prod via Ansible.

✅ Sends notification to Slack.

Check:

SonarQube dashboard: code metrics.

Nexus: artifact stored.

Tomcat: app accessible at
http://<dev|stage|prod-ip>:8080/webapp/

Grafana: monitoring data.

Slack: build notifications.


🎯 Outcome

You now have a complete enterprise-grade CI/CD environment:

Continuous Integration → Jenkins + Maven + SonarQube

Continuous Delivery → Nexus + Ansible + Tomcat

Continuous Monitoring → Prometheus + Grafana

Continuous Feedback → Slack + Splunk


Summary
======

Step 1 — Jenkins + Maven + Ansible installation and configuration

(Server: jenkins-maven-ansible on Amazon Linux 2 AMI)

Ports to open:
22 (SSH), 8080 (Jenkins), 9100 (Node Exporter)

Once launched, connect via SSH:

ssh -i <your-key>.pem ec2-user@<jenkins_public_ip>
sudo su -


2️⃣ Install Java 11 (required for Jenkins & Maven)

yum update -y
amazon-linux-extras install java-openjdk11 -y
java -version

You should see something like:

openjdk version "11.0.x"

⚙️ 3️⃣ Install Jenkins


wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo
rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io-2023.key
yum install jenkins -y
systemctl enable jenkins
systemctl start jenkins
systemctl status jenkins

🧠 Verify Jenkins:
Open in browser → http://<public-ip>:8080

Get the unlock key:

cat /var/lib/jenkins/secrets/initialAdminPassword

Then follow the setup wizard:

Install suggested plugins

Create admin user

URL → http://<public-ip>:8080/

⚙️ 4️⃣ Install Git and Maven

yum install git -y

# Install Maven
wget https://downloads.apache.org/maven/maven-3/3.9.11/binaries/apache-maven-3.9.11-bin.tar.gz
tar -xvzf apache-maven-3.9.11-bin.tar.gz -C /opt/
ln -s /opt/apache-maven-3.9.11 /opt/maven


Add Maven to PATH:

cat >> /etc/profile.d/maven.sh <<EOF
export M2_HOME=/opt/maven
export MAVEN_HOME=/opt/maven
export PATH=\$M2_HOME/bin:\$PATH
EOF
source /etc/profile.d/maven.sh
mvn -version

✅ Should display Maven and Java versions.

⚙️ 6️⃣ Add Jenkins User to Sudoers

This ensures Jenkins can run Ansible commands during deployment.

echo "jenkins ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers


⚙️ 7️⃣ Install Node Exporter (for Prometheus monitoring)

This allows Prometheus to collect metrics from this server.

useradd --no-create-home --shell /bin/false node_exporter
cd /opt
curl -LO https://github.com/prometheus/node_exporter/releases/download/v1.8.2/node_exporter-1.8.2.linux-amd64.tar.gz
tar xvf node_exporter-1.8.2.linux-amd64.tar.gz
mv node_exporter-1.8.2.linux-amd64 node_exporter

cat > /etc/systemd/system/node_exporter.service <<EOF
[Unit]
Description=Node Exporter
After=network.target
[Service]
User=node_exporter
ExecStart=/opt/node_exporter/node_exporter
[Install]
WantedBy=default.target
EOF

systemctl daemon-reload
systemctl enable node_exporter
systemctl start node_exporter
systemctl status node_exporter


Verify:

curl http://localhost:9100/metrics

⚙️ 8️⃣ Set up Jenkins Global Tools

Go to Manage Jenkins → Global Tool Configuration

JDK: /usr/lib/jvm/java-11-openjdk

Maven: /opt/maven

Git: /usr/bin/git

Ansible: (CLI available at /usr/bin/ansible)


⚙️ 9️⃣ Install Jenkins Plugins

From Jenkins → Manage Plugins → Available tab, install:

Plugin Name


| Plugin Name             | Purpose            |
| ----------------------- | ------------------ |
| Git                     | Clone repos        |
| Pipeline                | Pipeline DSL       |
| Maven Integration       | Maven builds       |
| SonarQube Scanner       | Code quality       |
| Nexus Artifact Uploader | Artifact push      |
| Ansible                 | Deployment         |
| Slack Notification      | Alerts             |
| Prometheus Metrics      | Jenkins monitoring |


***Restart Jenkins after plugin install.

🎯 PHASE 2 — SonarQube Setup and Integration

Server: sonarqube
AMI: Ubuntu 20.04 (t2.medium or higher → 4GB+ RAM, recommended 8GB)
Ports to open: 22, 9000, 9100

⚙️ 1️⃣ Connect to the instance


ssh -i <your-key>.pem ubuntu@<sonarqube-public-ip>
sudo su -


⚙️ 2️⃣ Install Java 11 (required for SonarQube)

apt update -y
apt install openjdk-11-jdk -y
java -version

✅ Expected:

openjdk version "11.0.x"


⚙️ 3️⃣ Create SonarQube user

adduser sonar
passwd sonar
usermod -aG sudo sonar

⚙️ 4️⃣ Install and configure PostgreSQL (SonarQube DB)

SonarQube requires a database — PostgreSQL is the standard choice.


apt install postgresql postgresql-contrib -y
systemctl enable postgresql
systemctl start postgresql


Login to PostgreSQL shell:

sudo -u postgres psql


Inside the shell:

CREATE DATABASE sonarqube;
CREATE USER sonar WITH ENCRYPTED PASSWORD 'sonar';
GRANT ALL PRIVILEGES ON DATABASE sonarqube TO sonar;
\q


Edit PostgreSQL configuration:

vi /etc/postgresql/12/main/pg_hba.conf


Change:

local   all             postgres                                peer

to


local   all             postgres                                md5


Then restart:

systemctl restart postgresql


⚙️ 5️⃣ Install SonarQube

cd /opt
wget https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-9.9.7.95000.zip
apt install unzip -y
unzip sonarqube-9.9.7.95000.zip
mv sonarqube-9.9.7.95000 sonarqube
chown -R sonar:sonar /opt/sonarqube


⚙️ 6️⃣ Configure SonarQube connection to PostgreSQL


vi /opt/sonarqube/conf/sonar.properties

Find and edit the following lines:

sonar.jdbc.username=sonar
sonar.jdbc.password=sonar
sonar.jdbc.url=jdbc:postgresql://localhost/sonarqube


Enable web port (9000):

sonar.web.port=9000

⚙️ 7️⃣ Run SonarQube as the sonar user


chown -R sonar:sonar /opt/sonarqube
su - sonar
cd /opt/sonarqube/bin/linux-x86-64
./sonar.sh start

✅ Verify:

./sonar.sh status


Then open:
👉 http://<sonarqube-public-ip>:9000
Login: admin / admin
You’ll be prompted to change your password.



⚙️ 8️⃣ Configure SonarQube as a service

Exit from the sonar user, then:

vi /etc/systemd/system/sonarqube.service

Paste:

[Unit]
Description=SonarQube service
After=syslog.target network.target

[Service]
Type=forking
ExecStart=/opt/sonarqube/bin/linux-x86-64/sonar.sh start
ExecStop=/opt/sonarqube/bin/linux-x86-64/sonar.sh stop
User=sonar
Group=sonar
Restart=always
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target


Then:

systemctl daemon-reload
systemctl enable sonarqube
systemctl start sonarqube
systemctl status sonarqube


⚙️ 9️⃣ Install Node Exporter (for Prometheus monitoring)

useradd --no-create-home --shell /bin/false node_exporter
cd /opt
curl -LO https://github.com/prometheus/node_exporter/releases/download/v1.8.2/node_exporter-1.8.2.linux-amd64.tar.gz
tar xvf node_exporter-1.8.2.linux-amd64.tar.gz
mv node_exporter-1.8.2.linux-amd64 node_exporter

cat > /etc/systemd/system/node_exporter.service <<EOF
[Unit]
Description=Node Exporter
After=network.target
[Service]
User=node_exporter
ExecStart=/opt/node_exporter/node_exporter
[Install]
WantedBy=default.target
EOF

systemctl daemon-reload
systemctl enable node_exporter
systemctl start node_exporter
systemctl status node_exporter

Verify:

⚙️ 🔗 10️⃣ Integrate SonarQube with Jenkins

Go back to your Jenkins UI (http://<jenkins-ip>:8080)

Step 1 — Install Plugin

Go to Manage Jenkins → Plugins → Available

Search for SonarQube Scanner

Install and restart Jenkins


Step 2 — Add SonarQube Server in Jenkins

Manage Jenkins → System → SonarQube servers

Add:

Name: SonarQube

Server URL: http://<sonarqube-ip>:9000

Server authentication token:

Go to SonarQube → My Account → Security → Generate Token (e.g., jenkins-token)

Add it in Jenkins Credentials as Secret Text

Choose it in the SonarQube configuration



Step 3 — Configure SonarQube Scanner tool

Manage Jenkins → Global Tool Configuration → SonarQube Scanner

Name: SonarScanner

Install automatically (select latest)



✅ SonarQube is now fully integrated with Jenkins.

Your pipeline can now analyze code quality during builds with:


withSonarQubeEnv('SonarQube') {
    sh 'mvn sonar:sonar'
}




🚀 PHASE 3 — Nexus Repository Setup and Integration

Server: nexus
AMI: Amazon Linux 2
Ports to open: 22, 8081, 9100


1️⃣ Connect to the Nexus Instance

ssh -i <your-key>.pem ec2-user@<nexus-public-ip>
sudo su -



⚙️ 2️⃣ Install Java 11

Nexus requires Java 8 or 11. We’ll use Java 11 to match Jenkins and SonarQube.

yum update -y
amazon-linux-extras install java-openjdk11 -y
java -version


✅ Expected:

openjdk version "11.0.x"



⚙️ 3️⃣ Download and Install Nexus Repository Manager


cd /opt
wget https://download.sonatype.com/nexus/3/latest-unix.tar.gz
tar -xvzf latest-unix.tar.gz
mv nexus-3* nexus
useradd nexus
chown -R nexus:nexus /opt/nexus


⚙️ 4️⃣ Configure Nexus Service

Edit Nexus configuration file

vi /opt/nexus/bin/nexus.rc


Change:

run_as_user="nexus"


⚙️ 5️⃣ Create Systemd Service for Nexus

vi /etc/systemd/system/nexus.service


[Unit]
Description=Nexus Repository Manager
After=network.target

[Service]
Type=forking
LimitNOFILE=65536
User=nexus
Group=nexus
ExecStart=/opt/nexus/bin/nexus start
ExecStop=/opt/nexus/bin/nexus stop
Restart=on-abort

[Install]
WantedBy=multi-user.target


Reload systemd and start Nexus:


systemctl daemon-reload
systemctl enable nexus
systemctl start nexus
systemctl status nexus


Wait 2–3 minutes, then open in your browser:
👉 http://<nexus-public-ip>:8081

✅ You’ll see the Nexus Repository Manager UI.

Retrieve admin password:

cat /opt/sonatype-work/nexus3/admin.password


Login with:

Username: admin
Password: <value from file>


Then set a new password (recommend admin for demo environments).



In the Nexus web interface:

Go to Settings (gear icon) → Repository → Repositories → Create repository

Choose maven2 (hosted)
Repeat these 3 times to create:


| Name                      | Type   | Version Policy | Layout Policy |
| ------------------------- | ------ | -------------- | ------------- |
| `maven-project-releases`  | hosted | Release        | Strict        |
| `maven-project-snapshots` | hosted | Snapshot       | Strict        |
| `maven-project-central`   | proxy  | Release        | Strict        |


Now create a group repository:

Choose maven2 (group)
Name: maven-project-group
Member Repositories: add the three above.
Save ✅

⚙️ 8️⃣ Install Node Exporter (for Prometheus Monitoring)

useradd --no-create-home --shell /bin/false node_exporter
cd /opt
curl -LO https://github.com/prometheus/node_exporter/releases/download/v1.8.2/node_exporter-1.8.2.linux-amd64.tar.gz
tar xvf node_exporter-1.8.2.linux-amd64.tar.gz
mv node_exporter-1.8.2.linux-amd64 node_exporter

cat > /etc/systemd/system/node_exporter.service <<EOF
[Unit]
Description=Node Exporter
After=network.target
[Service]
User=node_exporter
ExecStart=/opt/node_exporter/node_exporter
[Install]
WantedBy=default.target
EOF

systemctl daemon-reload
systemctl enable node_exporter
systemctl start node_exporter
systemctl status node_exporter


✅ Verify:

curl http://localhost:9100/metrics

curl http://localhost:9100/metrics



⚙️ 9️⃣ Configure Maven to Use Nexus (on Jenkins Server)

On your Jenkins server, edit Maven settings:


vi /opt/maven/conf/settings.xml


Add inside <servers> section:

<server>
  <id>nexus-releases</id>
  <username>admin</username>
  <password>admin</password>
</server>

<server>
  <id>nexus-snapshots</id>
  <username>admin</username>
  <password>admin</password>
</server>


Then add a <mirror> section (below <servers>):

<mirror>
  <id>nexus</id>
  <mirrorOf>*</mirrorOf>
  <url>http://<nexus-private-ip>:8081/repository/maven-project-group/</url>
</mirror>


Save and exit.

⚙️ 🔗 10️⃣ Integrate Nexus with Jenkins

Go to Jenkins → Manage Jenkins → Credentials → System → Global credentials (unrestricted)

Add:

Kind: Username with password

Username: admin

Password: admin

ID: nexus-credentials


Then install the Nexus Artifact Uploader plugin:

Manage Jenkins → Plugins → Available

Search for Nexus Artifact Uploader

Install and restart Jenkins




✅ Jenkinsfile snippet to upload artifacts to Nexus:

stage('Upload Artifact to Nexus') {
    steps {
        nexusArtifactUploader(
            nexusVersion: 'nexus3',
            protocol: 'http',
            nexusUrl: '<nexus-private-ip>:8081',
            groupId: 'com.demo.app',
            version: "${BUILD_NUMBER}",
            repository: 'maven-project-releases',
            credentialsId: 'nexus-credentials',
            artifacts: [
                [artifactId: 'webapp', classifier: '', file: 'target/webapp.war', type: 'war']
            ]
        )
    }
}


✅ Now Nexus is fully functional and linked to Jenkins.


At this stage:

Jenkins builds your project with Maven

SonarQube scans it

Nexus stores the artifact

Next up, we’ll set up the Tomcat servers (Dev, Stage, Prod) and configure Ansible for automated deployments from Jenkins.


🌍 PHASE 4 — Tomcat + Ansible Deployment Setup

We’ll configure three EC2 instances:

| Environment | Name           | AMI            | Open Ports                                    |
| ----------- | -------------- | -------------- | --------------------------------------------- |
| Development | `dev-tomcat`   | Amazon Linux 2 | 22 (SSH), 8080 (Tomcat), 9100 (Node Exporter) |
| Staging     | `stage-tomcat` | Amazon Linux 2 | same                                          |
| Production  | `prod-tomcat`  | Amazon Linux 2 | same                                          |



⚙️ 1️⃣ Launch and Connect to each Instance

SSH into each:

ssh -i <your-key>.pem ec2-user@<instance-public-ip>
sudo su -


2️⃣ Install Tomcat 9

yum update -y
amazon-linux-extras install tomcat9 -y
systemctl enable tomcat
systemctl start tomcat
systemctl status tomcat



Check in browser:
👉 http://<instance-public-ip>:8080
✅ You should see the default Tomcat homepage.


⚙️ 3️⃣ Enable Manager and Host Manager Access

 vi /usr/share/tomcat/conf/tomcat-users.xml


Add between <tomcat-users> and </tomcat-users>

<role rolename="manager-gui"/>
<role rolename="manager-script"/>
<user username="admin" password="admin" roles="manager-gui,manager-script"/>


Restart:

systemctl restart tomcat


⚙️ 4️⃣ Add Ansible Deployment User

On each Tomcat server:

useradd ansibleadmin
echo ansibleadmin | passwd ansibleadmin --stdin
echo "ansibleadmin ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers


Enable password authentication:

sed -i 's/PasswordAuthentication no/PasswordAuthentication yes/g' /etc/ssh/sshd_config
systemctl restart sshd


install node exporter for monitoring see above



⚙️ 6️⃣ Configure Ansible on the Jenkins Server

Go to your jenkins-maven-ansible server.

Create an inventory file:

vi /etc/ansible/hosts

Add:

[dev]
<dev-private-ip> ansible_user=ansibleadmin ansible_password=ansibleadmin

[stage]
<stage-private-ip> ansible_user=ansibleadmin ansible_password=ansibleadmin

[prod]
<prod-private-ip> ansible_user=ansibleadmin ansible_password=ansibleadmin


Test connectivity:

ansible all -m ping


✅ You should see “pong” from each host.

⚙️ 7️⃣ Create Deployment Playbook

mkdir -p /opt/ansible/playbooks
vi /opt/ansible/playbooks/deploy.yml


Add:

---
- name: Deploy WAR to Tomcat
  hosts: "{{ target_env }}"
  become: yes
  tasks:
    - name: Stop Tomcat
      service:
        name: tomcat
        state: stopped

    - name: Clean old deployment
      file:
        path: /usr/share/tomcat/webapps/webapp.war
        state: absent

    - name: Download WAR from Nexus
      get_url:
        url: "http://<nexus-private-ip>:8081/repository/maven-project-releases/com/demo/app/webapp/{{ build_number }}/webapp-{{ build_number }}.war"
        dest: /usr/share/tomcat/webapps/webapp.war
        url_username: admin
        url_password: admin

    - name: Start Tomcat
      service:
        name: tomcat
        state: started


   ⚙️ 8️⃣ Add Ansible Credentials in Jenkins

In Jenkins:

Go to Manage Jenkins → Credentials → Global

Add credentials:

Kind: Username with password

Username: ansibleadmin

Password: ansibleadmin

ID: ansible-credentials


 ⚙️ 9️⃣ Jenkinsfile Deployment Stages

Below your Nexus upload stage, add:


 stage('Deploy to Dev') {
    steps {
        ansiblePlaybook(
            playbook: '/opt/ansible/playbooks/deploy.yml',
            inventory: '/etc/ansible/hosts',
            credentialsId: 'ansible-credentials',
            extraVars: [
                target_env: 'dev',
                build_number: "${BUILD_NUMBER}"
            ]
        )
    }
}

stage('Deploy to Stage') {
    steps {
        ansiblePlaybook(
            playbook: '/opt/ansible/playbooks/deploy.yml',
            inventory: '/etc/ansible/hosts',
            credentialsId: 'ansible-credentials',
            extraVars: [
                target_env: 'stage',
                build_number: "${BUILD_NUMBER}"
            ]
        )
    }
}

stage('Deploy to Prod') {
    steps {
        ansiblePlaybook(
            playbook: '/opt/ansible/playbooks/deploy.yml',
            inventory: '/etc/ansible/hosts',
            credentialsId: 'ansible-credentials',
            extraVars: [
                target_env: 'prod',
                build_number: "${BUILD_NUMBER}"
            ]
        )
    }
}


   
10️⃣ Test Deployment

Run your Jenkins pipeline.

Observe Ansible output in Jenkins logs.

Confirm app deployed successfully:


http://<dev-ip>:8080/webapp/
http://<stage-ip>:8080/webapp/
http://<prod-ip>:8080/webapp/


✅ You now have fully automated build + scan + artifact upload + deployment.

Next, we’ll configure Prometheus & Grafana to monitor Jenkins, SonarQube, Nexus, and all Tomcat environments.



🚀 PHASE 5 — Prometheus + Grafana Monitoring & Alerts Integration

You’ll set up:

✅ Prometheus – Metrics collection

✅ Grafana – Visualization & Alerts

✅ Node Exporter – System metrics

✅ Blackbox Exporter – Application uptime

✅ Jenkins, Tomcat, SonarQube, Nexus monitoring

✅ Grafana Alerts to Slack or Email



| Component  | Name                | AMI            | Open Ports                                                            |
| ---------- | ------------------- | -------------- | --------------------------------------------------------------------- |
| Monitoring | `monitoring-server` | Amazon Linux 2 | 22 (SSH), 9090 (Prometheus), 3000 (Grafana), 9115 (Blackbox Exporter) |


SSH in:

ssh -i <your-key>.pem ec2-user@<monitoring-public-ip>
sudo su -
yum update -y


⚙️ 2️⃣ Install Prometheus

useradd --no-create-home --shell /bin/false prometheus
mkdir /etc/prometheus /var/lib/prometheus
cd /opt
curl -LO https://github.com/prometheus/prometheus/releases/download/v2.55.0/prometheus-2.55.0.linux-amd64.tar.gz
tar xvf prometheus-2.55.0.linux-amd64.tar.gz
mv prometheus-2.55.0.linux-amd64 prometheus
cp prometheus/prometheus /usr/local/bin/
cp prometheus/promtool /usr/local/bin/
  

  ⚙️ 3️⃣ Configure Prometheus

  vi /etc/prometheus/prometheus.yml

  Add:

  global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'node_exporter'
    static_configs:
      - targets: ['<jenkins-private-ip>:9100', '<sonarqube-private-ip>:9100', '<nexus-private-ip>:9100',
                  '<dev-tomcat-private-ip>:9100', '<stage-tomcat-private-ip>:9100', '<prod-tomcat-private-ip>:9100']

  - job_name: 'jenkins'
    metrics_path: /prometheus
    static_configs:
      - targets: ['<jenkins-private-ip>:8080']

  - job_name: 'sonarqube'
    metrics_path: /api/monitoring/metrics
    static_configs:
      - targets: ['<sonarqube-private-ip>:9000']

  - job_name: 'blackbox'
    metrics_path: /probe
    params:
      module: [http_2xx]
    static_configs:
      - targets:
          - http://<dev-tomcat-private-ip>:8080/webapp/
          - http://<stage-tomcat-private-ip>:8080/webapp/
          - http://<prod-tomcat-private-ip>:8080/webapp/
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: localhost:9115



⚙️ 4️⃣ Create Prometheus Service

cat > /etc/systemd/system/prometheus.service <<EOF
[Unit]
Description=Prometheus
After=network.target
[Service]
User=prometheus
ExecStart=/usr/local/bin/prometheus --config.file=/etc/prometheus/prometheus.yml --storage.tsdb.path=/var/lib/prometheus/
Restart=always
[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable prometheus
systemctl start prometheus


Check:
👉 http://<monitoring-public-ip>:9090


⚙️ 5️⃣ Install Blackbox Exporter

cd /opt
curl -LO https://github.com/prometheus/blackbox_exporter/releases/download/v0.25.0/blackbox_exporter-0.25.0.linux-amd64.tar.gz
tar xvf blackbox_exporter-0.25.0.linux-amd64.tar.gz
mv blackbox_exporter-0.25.0.linux-amd64 blackbox_exporter
cp blackbox_exporter/blackbox_exporter /usr/local/bin/


Create service:

cat > /etc/systemd/system/blackbox_exporter.service <<EOF
[Unit]
Description=Blackbox Exporter
After=network.target
[Service]
ExecStart=/usr/local/bin/blackbox_exporter --config.file=/opt/blackbox_exporter/blackbox.yml
Restart=always
[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable blackbox_exporter
systemctl start blackbox_exporter

Check:
👉 http://<monitoring-public-ip>:9115/targets


⚙️ 6️⃣ Install Grafana

cat <<EOF > /etc/yum.repos.d/grafana.repo
[grafana]
name=Grafana
baseurl=https://packages.grafana.com/oss/rpm
repo_gpgcheck=1
enabled=1
gpgcheck=1
gpgkey=https://packages.grafana.com/gpg.key
EOF

yum install grafana -y
systemctl enable grafana-server
systemctl start grafana-server


Check:
👉 http://<monitoring-public-ip>:3000
Login with admin / admin → change password.

⚙️ 7️⃣ Add Prometheus Data Source

In Grafana:

⚙️ → Data Sources → Add data source

Choose Prometheus

URL: http://localhost:9090

Save & Test ✅


| Tool                  | Dashboard ID |
| --------------------- | ------------ |
| Node Exporter (Linux) | **1860**     |
| Tomcat                | **11462**    |
| Jenkins               | **9964**     |
| SonarQube             | **14804**    |
| Nexus                 | **12339**    |
| Blackbox              | **7587**     |



⚙️ 9️⃣ Set Up Alerts

Example alert: CPU > 80 %

In Grafana → Alerting → Contact points → New contact point
Choose:

Slack (paste your webhook)
or

Email (SMTP config)

Then create rules:

CPU Usage Alert:

expr: 100 - (avg by (instance) (irate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 80
for: 2m
labels:
  severity: critical
annotations:
  description: "CPU usage >80% on {{ $labels.instance }}"


  ⚙️ 10️⃣ Integrate with Jenkins

Install Prometheus metrics plugin in Jenkins:
Manage Jenkins → Plugins → Available → Search “Prometheus metrics” → Install.

Restart Jenkins.

Then Prometheus can scrape Jenkins metrics from:
👉 http://<jenkins-ip>:8080/prometheus

✅ Add that job under Prometheus’s scrape_configs.

✅ You now have full monitoring coverage:

Jenkins build health

SonarQube & Nexus uptime

Tomcat performance per environment

Node Exporter system metrics

Blackbox HTTP availability checks

Alerts via Slack or Email


Excellent, Ernesto 👏 — now we’re entering the final phase (Phase 6): Slack Integration for Jenkins & Prometheus Alerts — this will give you real-time notifications whenever:
✅ a Jenkins pipeline succeeds or fails, and
✅ Prometheus detects a high CPU/memory usage, service outage, or vulnerability alert.

💬 PHASE 6 — Slack Alert Integration

You’ll set up two alert channels:

1️⃣ Jenkins → Slack (for pipeline notifications)
2️⃣ Prometheus → Slack (for system & app alerts)

⚙️ 1️⃣ Create a Slack App and Webhook
🧩 Step 1: Create App

Go to https://api.slack.com/apps

Click “Create New App” → From Scratch

Name: DevOpsAlerts

Workspace: your team workspace

🧩 Step 2: Add Incoming Webhook

In the left panel → Incoming Webhooks → Activate Incoming Webhooks

Click “Add New Webhook to Workspace”

Choose your channel (e.g., #devops-alerts)

Copy the Webhook URL (looks like):

https://hooks.slack.com/services/T00000000/B00000000/XXXXXXXXXXXXXXXXXXXXXXXX

You’ll use this same URL for both Jenkins and Prometheus.


⚙️ 2️⃣ Jenkins → Slack Notifications
🧩 Step 1: Install Plugin

In Jenkins UI:

Go to Manage Jenkins → Plugins → Available

Search for Slack Notification Plugin

Install and restart Jenkins


🧩 Step 2: Configure Global Slack Settings

Manage Jenkins → Configure System → Slack

Workspace: (optional)

Integration Token: paste your Slack webhook

Default Channel: #devops-alerts

Save ✅

🧩 Step 3: Add Slack Step in Jenkinsfile

Add this at the end of your Jenkinsfile:

post {
    success {
        slackSend (
            channel: '#devops-alerts',
            color: 'good',
            message: "✅ SUCCESS: Job '${env.JOB_NAME} [${env.BUILD_NUMBER}]' completed successfully. \nCheck details: ${env.BUILD_URL}"
        )
    }
    failure {
        slackSend (
            channel: '#devops-alerts',
            color: 'danger',
            message: "❌ FAILED: Job '${env.JOB_NAME} [${env.BUILD_NUMBER}]' failed. \nCheck logs: ${env.BUILD_URL}"
        )
    }
    unstable {
        slackSend (
            channel: '#devops-alerts',
            color: 'warning',
            message: "⚠️ UNSTABLE: Job '${env.JOB_NAME} [${env.BUILD_NUMBER}]' had issues. \nCheck: ${env.BUILD_URL}"
        )
    }
}


✅ Now Jenkins will post directly to your Slack channel after every build.


⚙️ 3️⃣ Prometheus → Slack Alerts
🧩 Step 1: Install Alertmanager

SSH into your monitoring server:

cd /opt
curl -LO https://github.com/prometheus/alertmanager/releases/download/v0.27.0/alertmanager-0.27.0.linux-amd64.tar.gz
tar xvf alertmanager-0.27.0.linux-amd64.tar.gz
mv alertmanager-0.27.0.linux-amd64 alertmanager
cp alertmanager/alertmanager /usr/local/bin/
cp alertmanager/amtool /usr/local/bin/


🧩 Step 2: Configure Alertmanager

vi /etc/alertmanager/alertmanager.yml


Add:

global:
  resolve_timeout: 5m

route:
  receiver: 'slack-notifications'
  group_wait: 10s
  group_interval: 1m
  repeat_interval: 10m

receivers:
  - name: 'slack-notifications'
    slack_configs:
      - send_resolved: true
        username: 'PrometheusBot'
        channel: '#devops-alerts'
        api_url: 'https://hooks.slack.com/services/T00000000/B00000000/XXXXXXXXXXXXXXXXXXXXXXXX'
        title: '{{ .CommonAnnotations.summary }}'
        text: '{{ .CommonAnnotations.description }}'




        🧩 Step 3: Create Systemd Service


   cat > /etc/systemd/system/alertmanager.service <<EOF
[Unit]
Description=Alertmanager
After=network.target
[Service]
ExecStart=/usr/local/bin/alertmanager --config.file=/etc/alertmanager/alertmanager.yml --storage.path=/var/lib/alertmanager/
Restart=always
[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable alertmanager
systemctl start alertmanager
     
   Check:
👉 http://<monitoring-public-ip>:9093


🧩 Step 4: Connect Prometheus to Alertmanager

Edit /etc/prometheus/prometheus.yml and add:

alerting:
  alertmanagers:
    - static_configs:
        - targets: ['localhost:9093']


  Reload Prometheus
  

  systemctl restart prometheus
      

 🧩 Step 5: Add Alert Rules

Create file:

vi /etc/prometheus/alert.rules.yml

Add:

groups:
  - name: system-alerts
    rules:
      - alert: HighCPUUsage
        expr: 100 - (avg by (instance) (irate(node_cpu_seconds_total{mode="idle"}[2m])) * 100) > 80
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "High CPU Usage Detected"
          description: "CPU usage > 80% on instance {{ $labels.instance }}"

      - alert: InstanceDown
        expr: up == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Instance Down"
          description: "Instance {{ $labels.instance }} is unreachable"

      - alert: TomcatAppDown
        expr: probe_success{job="blackbox"} == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Tomcat App is Down"
          description: "WebApp on {{ $labels.instance }} is unreachable"


    Include in Prometheus config:



rule_files:
  - "/etc/prometheus/alert.rules.yml"

Restart Prometheus:

systemctl restart prometheus


| Alert Type                    | Source                | Channel                  |
| ----------------------------- | --------------------- | ------------------------ |
| Jenkins Build Success/Failure | Jenkins               | Slack (`#devops-alerts`) |
| High CPU, Memory, or Disk     | Prometheus            | Slack                    |
| Instance or WebApp Down       | Prometheus + Blackbox | Slack                    |
| SonarQube or Nexus Down       | Prometheus            | Slack                    |



⚡ Test It

Stop a Tomcat instance → Slack should alert “Tomcat App is Down”

Run a failing Jenkins build → Slack posts “FAILED Job”

Trigger a CPU spike → Slack posts “High CPU Usage Detected”


Ernesto, your end-to-end enterprise DevOps pipeline is now complete:

Code → Build → Scan → Upload → Deploy → Monitor → Alert


Complete pipeline for the above
===============================

pipeline {
    agent { label 'agent1' }

    environment {
        MAVEN_HOME = "/usr/share/maven"
        PATH = "${MAVEN_HOME}/bin:${PATH}"
        SONARQUBE = "sonarqube-server"
        NEXUS_REPO = "maven-project-releases"
        NEXUS_URL = "http://<nexus-private-ip>:8081"
        NEXUS_CREDENTIALS = "nexus-credentials"
        ANSIBLE_CREDS = "ansible-credentials"
        SLACK_CHANNEL = "#devops-alerts"
    }

    options {
        ansiColor('xterm')
        timestamps()
    }

    stages {

        stage('Checkout Source Code') {
            steps {
                git branch: 'main', url: 'https://github.com/Nforgwei/maven-web-application.git'
            }
        }

        stage('Build with Maven') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('SonarQube Code Analysis') {
            steps {
                withSonarQubeEnv("${SONARQUBE}") {
                    sh 'mvn sonar:sonar'
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 2, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Trivy Security Scan') {
            steps {
                sh '''
                trivy fs --exit-code 0 --severity LOW,MEDIUM . > trivy_low_medium.txt
                trivy fs --exit-code 1 --severity HIGH,CRITICAL . > trivy_high_critical.txt || true
                '''
            }
        }

        stage('Upload Artifact to Nexus') {
            steps {
                sh """
                mvn deploy:deploy-file \
                  -DgroupId=com.demo.app \
                  -DartifactId=webapp \
                  -Dversion=${BUILD_NUMBER} \
                  -Dpackaging=war \
                  -Dfile=target/webapp.war \
                  -DrepositoryId=nexus \
                  -Durl=${NEXUS_URL}/repository/${NEXUS_REPO}/ \
                  -DgeneratePom=true
                """
            }
        }

        stage('Deploy to DEV Environment') {
            steps {
                ansiblePlaybook(
                    playbook: '/opt/ansible/playbooks/deploy.yml',
                    inventory: '/etc/ansible/hosts',
                    credentialsId: "${ANSIBLE_CREDS}",
                    extraVars: [
                        target_env: 'dev',
                        build_number: "${BUILD_NUMBER}"
                    ]
                )
            }
        }

        stage('Deploy to STAGE Environment') {
            steps {
                input message: "Approve deployment to STAGING?"
                ansiblePlaybook(
                    playbook: '/opt/ansible/playbooks/deploy.yml',
                    inventory: '/etc/ansible/hosts',
                    credentialsId: "${ANSIBLE_CREDS}",
                    extraVars: [
                        target_env: 'stage',
                        build_number: "${BUILD_NUMBER}"
                    ]
                )
            }
        }

        stage('Deploy to PROD Environment') {
            steps {
                input message: "Approve deployment to PRODUCTION?"
                ansiblePlaybook(
                    playbook: '/opt/ansible/playbooks/deploy.yml',
                    inventory: '/etc/ansible/hosts',
                    credentialsId: "${ANSIBLE_CREDS}",
                    extraVars: [
                        target_env: 'prod',
                        build_number: "${BUILD_NUMBER}"
                    ]
                )
            }
        }
    }

    post {
        success {
            slackSend (
                channel: "${SLACK_CHANNEL}",
                color: 'good',
                message: "✅ SUCCESS: Job '${env.JOB_NAME} [${env.BUILD_NUMBER}]' completed successfully. \nCheck details: ${env.BUILD_URL}"
            )
        }

        failure {
            slackSend (
                channel: "${SLACK_CHANNEL}",
                color: 'danger',
                message: "❌ FAILED: Job '${env.JOB_NAME} [${env.BUILD_NUMBER}]' failed. \nCheck logs: ${env.BUILD_URL}"
            )
        }

        unstable {
            slackSend (
                channel: "${SLACK_CHANNEL}",
                color: 'warning',
                message: "⚠️ UNSTABLE: Job '${env.JOB_NAME} [${env.BUILD_NUMBER}]' had warnings. \nCheck: ${env.BUILD_URL}"
            )
        }

        always {
            echo "Pipeline finished. Prometheus metrics will capture build status automatically."
        }
    }
}


     
              
     ⚙️ What This Pipeline Does



| Stage                     | Purpose                                              |
| ------------------------- | ---------------------------------------------------- |
| **Checkout**              | Pulls latest code from GitHub                        |
| **Build**                 | Compiles with Maven and packages WAR                 |
| **SonarQube**             | Runs static code analysis                            |
| **Quality Gate**          | Waits for SonarQube approval                         |
| **Trivy Scan**            | Scans code for vulnerabilities                       |
| **Nexus Upload**          | Uploads WAR artifact to Nexus repository             |
| **Ansible Deploy**        | Deploys artifact to Dev → Stage → Prod Tomcat        |
| **Slack Alerts**          | Notifies build status in Slack                       |
| **Prometheus Monitoring** | Prometheus scrapes Jenkins job metrics automatically |





🔐 Pre-requisites Recap

✅ Jenkins Plugins installed:

Maven Integration

SonarQube Scanner

Ansible Plugin

Slack Notification Plugin

Prometheus Metrics Plugin

Pipeline Utility Steps

✅ Credentials configured:

nexus-credentials

ansible-credentials

Slack webhook configured globally

✅ Agents & Servers:

Jenkins master + agent1

SonarQube + PostgreSQL

Nexus

Tomcat (Dev, Stage, Prod)

Monitoring server (Prometheus + Grafana)


 Phase 7   Containerization with Docker and Kubernetes
     ------------------------------------------------------


     We’ll add these new goals:

🐳 Build and push Docker images from Jenkins

🏗️ Store and pull images from a registry (Docker Hub or Nexus Docker repo)

☸️ Deploy containers to Kubernetes (Dev, Stage, Prod namespaces)

🔍 Integrate with existing monitoring (Prometheus/Grafana)

🔔 Keep Slack alerts for build/deploy status



 A, Replace Tomcat WAR Deployment with Docker Image Deployment

    Currently, you deploy WAR files to Tomcat.
    We’ll instead:

    Steps:

        1,Build a Docker image containing the web app + Tomcat runtime

        2,Push it to a registry

        3,Deploy the image to K8s pods via YAML manifests or Helm charts



  B, 🧱 2️⃣ Dockerfile

     Create a Dockerfile in your project root:

     FROM tomcat:9.0.82-jdk11-openjdk
     LABEL maintainer="ernesto"
     COPY target/webapp.war /usr/local/tomcat/webapps/webapp.war
     EXPOSE 8080
     CMD ["catalina.sh", "run"]

  🧭 Where to Create Your Dockerfile and Build Docker Images
✅   Option 1: Jenkins Build Agent (Recommended)

    Best practice:
    You should create and build your Dockerfile on the Jenkins build agent (slave) — not directly on the application server (like Tomcat or Kubernetes nodes).

    Here’s why:

     Reason	           Explanation
🧱 Isolation:       	Jenkins agent can build in a clean, reproducible environment.
🧩 CI/CD Integration:	Jenkins already handles Maven, Trivy, SonarQube, and Nexus. Adding Docker build here fits perfectly.
🔐 Security:	        Application servers (Tomcat/K8s) stay clean — no Docker build tools or Jenkins dependencies.
⚙️ Automation:	        The Dockerfile stays in your source code repo (GitHub), and Jenkins automatically builds and pushes images to Docker Hub or Nexus repo.




    ⚙️ Recommended Setup
    Server	             Role	                   Installed Components
🧰 Jenkins Master	  Pipeline Orchestration	       Jenkins, required plugins, credentials
⚙️ Jenkins Agent (agent1)	Build & CI/CD execution 	Maven, Docker, Trivy, Sonar Scanner, kubectl
🧱 Nexus Server	         Artifact Repository	        Nexus
🔍 SonarQube Server	     Code Quality Analysis	       SonarQube + PostgreSQL
🐳 Kubernetes Cluster or Tomcat Server	Deployment Target	Kubernetes nodes with Docker runtime / Tomcat
📊 Prometheus + Grafana	Monitoring	Node Exporter, Blackbox Exporter


 Steps to build : Build Dockerfile on Jenkins Agent

 1, Login to your Jenkins agent (build server)

    ssh ec2-user@<jenkins-agent-public-ip>

2, Ensure Docker is installed and running:

   sudo yum install -y docker
   sudo systemctl enable docker
   sudo systemctl start docker
   sudo usermod -aG docker jenkins

3,Verify Docker:

 docker version

4, Clone your GitHub repository:

   git clone https://github.com/Nforgwei/maven-web-application.git
   cd maven-web-application

5, Create your Dockerfile inside this directory:


   vi Dockerfile  and paste
   
   FROM tomcat:9.0.82-jdk11-openjdk
   LABEL maintainer="nforgwei"
   COPY target/webapp.war /usr/local/tomcat/webapps/webapp.war
   EXPOSE 8080
   CMD ["catalina.sh", "run"]
 
   Save and quit


 6,Build and test the image locally:

  mvn clean package
  docker build -t nforgwei/maven-webapp:v1 .
  docker run -d -p 8080:8080 nforgwei/maven-webapp:v1


7,Push to Docker Hub (once tested):

   docker login
   docker push nforgwei/maven-webapp:v1

8,Then integrate this into your Jenkinsfile so Jenkins does this automatically every time you commit. 

  

  Perfect, Ernesto ✅ — let’s walk step-by-step through how to configure your Jenkins agent (agent1) to securely build and push Docker images to Docker Hub using credentials.


  1, Launch your Jenkins server and 
     Agent1 server: Install the following 
                  docker, git, maven

  **Make sure you have a Docker Hub account e.g nforgwei

 2, . Install Docker on agent1


      sudo yum update -y     # or apt update -y
      sudo yum install docker -y
      sudo systemctl enable docker
      sudo systemctl start docker
      sudo usermod -aG docker jenkins

     **Restart Jenkins service or reboot the node after adding Jenkins to the Docker group.

3,Add Docker Hub Credentials in Jenkins


   Go to Jenkins Dashboard → Manage Jenkins → Credentials → Global → Add Credentials

Choose:

Kind: Username with password

Username: your Docker Hub username (nforgwei)

Password: your Docker Hub password or personal access token

ID: dockerhub_credentials

Description: Docker Hub access

✅ You’ll reference this credential ID (dockerhub_credentials) in your pipeline.

4,Configure Jenkins Agent (agent1)

   Go to Manage Jenkins → Nodes → agent1

Confirm:

Node labels: agent1

Remote root directory: /home/jenkins

Launch method: SSH or JNLP

Environment variables (optional):
DOCKER_HOST=unix:///var/run/docker.sock

**Make sure Jenkins can execute Docker commands on this node.

  Test it: 

  sudo su - jenkins
  docker ps
 
 If it works, you’re ready.


5,Jenkins Pipeline Example

Here’s a sample Declarative Jenkinsfile that builds a Docker image, tags it, and pushes it to Docker Hub:

pipeline {
    agent { label 'agent1' }

    environment {
        DOCKER_HUB_REPO = 'nforgwei/maven-web-app'
        DOCKER_CREDENTIALS = 'dockerhub_credentials'
    }

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/Nforgwei/maven-web-application.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    dockerImage = docker.build("${DOCKER_HUB_REPO}:${BUILD_NUMBER}")
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                script {
                    docker.withRegistry('https://index.docker.io/v1/', "${DOCKER_CREDENTIALS}") {
                        dockerImage.push()
                        dockerImage.push('latest')
                    }
                }
            }
        }

        stage('Clean Up') {
            steps {
                sh "docker rmi ${DOCKER_HUB_REPO}:${BUILD_NUMBER} || true"
                sh "docker rmi ${DOCKER_HUB_REPO}:latest || true"
            }
        }
    }
}

6, Verify

   Once pipeline runs:

   Go to https://hub.docker.com/repository/docker/nforgwei/maven-web-app

    You’ll see tags like 1, 2, or latest.


   how to create a Webhook in GitHub:

   This tells GitHub to notify Jenkins when new commits are pushed.

➤ On GitHub:

Go to your repo:
👉 https://github.com/Nforgwei/maven-web-application

Click Settings → Webhooks → Add webhook

Fill in:

Payload URL:http://<your-jenkins-server-public-ip>:8080/github-webhook/


Content type:
application/json

Which events would you like to trigger this webhook?
→ Choose “Just the push event”

Active: ✅ checked

Click Add webhook

🔒 If Jenkins is behind a firewall or not public, you can use a GitHub App or ngrok to expose it temporarily for testing.


Step 2. Configure Jenkins Job for GitHub Integration

In Jenkins, create a Pipeline job (not freestyle).

Under Pipeline → Definition, choose:

Pipeline script from SCM

SCM: Git

Repository URL: https://github.com/Nforgwei/maven-web-application.git

Branch Specifier: */main (or your default branch)

Script Path: Jenkinsfile

Under Build Triggers, select:

✅ GitHub hook trigger for GITScm polling

This means Jenkins listens for webhook events instead of polling.


🧱 Step 3. Update Jenkinsfile (Fully Automated)

Here’s the complete automated Jenkinsfile that builds and pushes your Docker image on every GitHub commit:


pipeline {
    agent { label 'agent1' }

    environment {
        DOCKER_HUB_REPO = 'nforgwei/maven-web-app'
        DOCKER_CREDENTIALS = 'dockerhub_credentials'
    }

    triggers {
        githubPush()   // Automatically triggers on every push to GitHub
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/Nforgwei/maven-web-application.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    echo "Building Docker image..."
                    dockerImage = docker.build("${DOCKER_HUB_REPO}:${BUILD_NUMBER}")
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                script {
                    echo "Pushing image to Docker Hub..."
                    docker.withRegistry('https://index.docker.io/v1/', "${DOCKER_CREDENTIALS}") {
                        dockerImage.push()
                        dockerImage.push('latest')
                    }
                }
            }
        }

        stage('Clean Up') {
            steps {
                echo "Cleaning up local Docker images..."
                sh "docker rmi ${DOCKER_HUB_REPO}:${BUILD_NUMBER} || true"
                sh "docker rmi ${DOCKER_HUB_REPO}:latest || true"
            }
        }
    }

    post {
        success {
            echo "✅ Build and push completed successfully!"
        }
        failure {
            echo "❌ Build failed. Please check the Jenkins logs."
        }
    }
}


Step 4. Test It

Commit a small change to your GitHub repo:


git add .
git commit -m "Trigger Jenkins auto-build"
git push origin main


Jenkins will receive the webhook → start the pipeline → build → push image to Docker Hub.

Check:

Jenkins console log for activity.

Docker Hub for the new tag.


💡 Optional Enhancements

Add Trivy scanning stage before pushing:

stage('Security Scan') {
    steps {
        sh 'trivy image ${DOCKER_HUB_REPO}:${BUILD_NUMBER}'
    }
}
 
 Add a deployment stage to automatically deploy the new image to Tomcat or Kubernetes.

Send Slack or email notifications when the build succeeds or fails.


Perfect, Ernesto 💪 — let’s now extend your Jenkinsfile to include two powerful new stages after the Docker image is pushed:

Trivy Security Scan → automatically scans your Docker image for vulnerabilities before it’s pushed to Docker Hub.

Tomcat Deployment → automatically deploys the newly built image to your remote Tomcat server (Dev, Staging, or Prod).

We’ll keep everything fully automated and secure.


🧠 High-Level Pipeline Flow

Here’s the full pipeline overview:

Stage	Description
🧾 Checkout	Pull latest code from GitHub
🧱 Build	Build Docker image
🔍 Trivy Scan	Scan Docker image for vulnerabilities
☁️ Push	Push image to Docker Hub
🚀 Deploy	Deploy image to remote Tomcat
🧹 Clean Up	Remove local images
✅ Post Actions	Notifications and cleanup


🔐 Pre-Requisites

Before editing the Jenkinsfile, make sure:

Trivy is installed on agent1:

 sudo rpm -ivh https://github.com/aquasecurity/trivy/releases/latest/download/trivy_0.55.0_Linux-64bit.rpm
trivy --version


Tomcat is installed on your remote server (Dev/Staging/Prod), and Jenkins can connect to it via SSH.

Add Tomcat deployment credentials in Jenkins:

Go to: Manage Jenkins → Credentials → Global → Add Credentials

Choose SSH Username with private key

ID: tomcat_deploy_key

Description: Tomcat deployment SSH key

Ensure your Tomcat server can receive the .war file or pull the latest Docker image (depending on your setup).

🧾 Full Jenkinsfile — with Trivy & Tomcat Deploy

Here’s the updated pipeline 👇

pipeline {
    agent { label 'agent1' }

    environment {
        DOCKER_HUB_REPO = 'nforgwei/maven-web-app'
        DOCKER_CREDENTIALS = 'dockerhub_credentials'
        TOMCAT_SERVER = 'ec2-user@<TOMCAT_SERVER_PUBLIC_IP>'   // Replace with actual Tomcat host
        TOMCAT_PATH = '/opt/tomcat/webapps'                    // Adjust if needed
    }

    triggers {
        githubPush()   // Trigger automatically on commit
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/Nforgwei/maven-web-application.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    echo "🏗️ Building Docker image..."
                    dockerImage = docker.build("${DOCKER_HUB_REPO}:${BUILD_NUMBER}")
                }
            }
        }

        stage('Trivy Security Scan') {
            steps {
                script {
                    echo "🔍 Scanning Docker image with Trivy..."
                    sh """
                        trivy image --exit-code 0 --severity HIGH,CRITICAL ${DOCKER_HUB_REPO}:${BUILD_NUMBER} > trivy-report.txt
                        echo "=== Vulnerability Summary ==="
                        grep -E "HIGH|CRITICAL" trivy-report.txt || echo "No high/critical vulnerabilities found"
                    """
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                script {
                    echo "☁️ Pushing Docker image to Docker Hub..."
                    docker.withRegistry('https://index.docker.io/v1/', "${DOCKER_CREDENTIALS}") {
                        dockerImage.push()
                        dockerImage.push('latest')
                    }
                }
            }
        }

        stage('Deploy to Tomcat') {
            steps {
                script {
                    echo "🚀 Deploying to Tomcat server..."
                    // Example: Copy WAR file or deploy container
                    sshagent(['tomcat_deploy_key']) {
                        sh """
                            ssh -o StrictHostKeyChecking=no ${TOMCAT_SERVER} 'sudo systemctl stop tomcat'
                            scp target/*.war ${TOMCAT_SERVER}:${TOMCAT_PATH}/ROOT.war
                            ssh ${TOMCAT_SERVER} 'sudo systemctl start tomcat'
                        """
                    }
                }
            }
        }

        stage('Clean Up') {
            steps {
                echo "🧹 Cleaning up local Docker images..."
                sh "docker rmi ${DOCKER_HUB_REPO}:${BUILD_NUMBER} || true"
                sh "docker rmi ${DOCKER_HUB_REPO}:latest || true"
            }
        }
    }

    post {
        success {
            echo "✅ Build, Scan, Push, and Deploy completed successfully!"
        }
        failure {
            echo "❌ Pipeline failed. Check the Jenkins logs for details."
        }
    }
}



