# 🚀 Jenkins CI/CD Pipeline with AWS S3 Integration

This project demonstrates a complete CI/CD pipeline using **Jenkins**, **Maven**, and **AWS S3**.

It automates:

* Pulling code from GitHub
* Building a Java application
* Uploading the artifact to an S3 bucket

---

# 📌 Prerequisites

Before starting, ensure you have:

* Ubuntu/Linux server
* Java (JDK 11 or 17)
* Maven
* AWS Account
* IAM User with S3 access

---

# ⚙️ Step 1: Install Java

```bash
sudo apt update
sudo apt install openjdk-17-jdk -y
java -version
```

---

# ⚙️ Step 2: Install Maven

```bash
sudo apt install maven -y
mvn -version
```

---

# ⚙️ Step 3: Install Jenkins

```bash
sudo apt update
sudo apt install fontconfig openjdk-17-jre -y

wget -q -O - https://pkg.jenkins.io/debian/jenkins.io.key | sudo tee \
  /usr/share/keyrings/jenkins-keyring.asc > /dev/null

echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
  https://pkg.jenkins.io/debian binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt update
sudo apt install jenkins -y
```

Start Jenkins:

```bash
sudo systemctl start jenkins
sudo systemctl enable jenkins
```

---

# 🔐 Step 4: Access Jenkins

Open in browser:

```
http://<your-server-ip>:8080
```

Get initial password:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

---

# 🔌 Step 5: Install Required Plugins

Go to:
**Manage Jenkins → Plugins → Available Plugins**

Install:

* Git Plugin
* Pipeline Plugin
* AWS Credentials Plugin
* Pipeline: AWS Steps (optional)

---

# ☁️ Step 6: Setup AWS Credentials in Jenkins

1. Go to:
   **Manage Jenkins → Credentials**

2. Add Credentials:

   * Type: AWS Credentials
   * ID: `ubuntu` (or any name)
   * Access Key ID
   * Secret Access Key

---

# 🪣 Step 7: Create S3 Bucket

In AWS:

* Go to S3
* Create bucket (e.g. `newb65buxx`)
* Keep default settings

---

# 📁 Step 8: Create Jenkins Pipeline Job

1. New Item → Pipeline
2. Configure → Pipeline Script

---

# 🧾 Step 9: Jenkins Pipeline Code

```groovy
pipeline {
    agent any

    stages {

        stage('Pull') {
            steps {
                git branch: 'main', url: 'https://github.com/mhprasanna-spec/EasyCRUD-Updated_k8s.git'
            }
        }

        stage('Build') {
            steps {
                sh '''
                    cd backend
                    mvn clean package -DskipTests
                '''
            }
        }

        stage('Upload to S3') {
            steps {
                withCredentials([aws(
                    accessKeyVariable: 'AWS_ACCESS_KEY_ID',
                    credentialsId: 'ubuntu',
                    secretKeyVariable: 'AWS_SECRET_ACCESS_KEY'
                )]) {
                    sh '''
                        aws s3 cp backend/target/student-registration-backend-0.0.1-SNAPSHOT.jar s3://newb65buxx/
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Build and Upload Successful!'
        }
        failure {
            echo 'Pipeline Failed!'
        }
    }
}
```

---

# ▶️ Step 10: Install AWS CLI (IMPORTANT)

```bash
sudo apt install awscli -y
aws --version
```

---

# 🔑 Step 11: Configure AWS CLI (Optional Test)

```bash
aws configure
```

Enter:

* Access Key
* Secret Key
* Region (e.g. ap-south-1)

---

# 🚀 Pipeline Flow

```
GitHub → Jenkins → Maven Build → JAR File → Upload to S3
```

---

# 📦 Output

After successful run:

* JAR file will be available in S3:

```
student-registration-backend-0.0.1-SNAPSHOT.jar
```

---

# 🔍 Troubleshooting

## ❌ Maven build fails

```bash
mvn clean package
```

Check dependencies and errors.

---

## ❌ S3 upload fails

* Verify AWS credentials
* Check IAM permissions
* Ensure bucket name is correct

---

## ❌ File not found

```bash
ls backend/target/
```

---

# 🧠 Key Concepts

* Jenkins Pipeline
* CI/CD Automation
* Maven Build Lifecycle
* AWS S3 Storage
* Credential Management

---

# 📌 Future Improvements

* Deploy JAR on EC2
* Add Docker support
* Kubernetes deployment
* Add testing stage

---

# 👨‍💻 Author

DevOps Learning Project 🚀
