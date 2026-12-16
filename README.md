# End-to-End AWS Project: Student Form Submission Pipeline
 
A web form hosted on **Amazon EC2** collects student information and exam marks and stores it in **Amazon DynamoDB**. A downstream **serverless ETL layer** (Lambda → S3 → Glue → S3) prepares the data for analysis in **Amazon Athena**, with monitoring through **CloudWatch** and alerts through **SNS**.
 
> 📄 The step-by-step notes and screenshots are in the Word document in this repository.
 
---
 
## Business Goal
 
Build a form that captures student records and their marks, store them in a backend database, and make the data available for analytics.
 
---
 
## Architecture
 
```mermaid
flowchart LR
    U[Student / user] -->|HTTP form| EC2[Amazon EC2<br/>Flask web app]
    EC2 -->|/save_data| DDB[(Amazon DynamoDB<br/>student, marks)]
    DDB --> L[AWS Lambda]
    L --> S3A[(Amazon S3<br/>raw)]
    S3A --> G[AWS Glue<br/>ETL]
    G --> S3B[(Amazon S3<br/>processed)]
    S3B --> A[Amazon Athena]
    L -.-> CW[CloudWatch<br/>monitoring]
    G -.-> CW
    G -.-> SNS[Amazon SNS<br/>notifications]
```
 
| Layer | Services | Purpose |
|---|---|---|
| Security | **IAM** | A dedicated IAM user for the project, so the root account is not used |
| Application | **EC2**, **DynamoDB** | Host the Flask form and persist the submissions |
| ETL | **Lambda**, **S3**, **Glue** | Export the DynamoDB data to S3 and transform it |
| Analytics | **Athena** | Query the processed data with SQL |
| Operations | **CloudWatch**, **SNS** | Monitor the Lambda and Glue runs and send notifications |
 
---
 
## Data Model
 
The form captures:
 
| Field | Example |
|---|---|
| Reg No | Student registration number |
| Name | Student name |
| Class | Class / standard |
| Math, English, Science, Computer | Subject marks |
 
The data is stored in two DynamoDB tables:
 
```mermaid
erDiagram
    STUDENT ||--o{ MARKS : has
    STUDENT {
        int id PK
        string name
        string class
        timestamp created_at
    }
    MARKS {
        int student_id FK
        string subject
        int math
        int english
        int science
        int computer
        timestamp created_at
    }
```
 
---
 
## Application Layer
 
A lightweight **Flask** app has two endpoints:
 
| Endpoint | Method | Description |
|---|---|---|
| `/` | GET | Renders the form (`index.html`) |
| `/save_data` | GET | Reads the submitted fields, saves them and redirects back to the form |
 
```python
from flask import Flask, render_template, request, redirect, url_for
 
app = Flask(__name__)
 
@app.route('/')
def home():
    return render_template('index.html')
 
@app.route('/save_data', methods=['GET'])
def save_data():
    regno    = request.args['regno']
    name     = request.args['name']
    standard = request.args['class']
    math     = request.args['math']
    english  = request.args['english']
    science  = request.args['science']
    computer = request.args['computer']
    # next step: write to the DynamoDB student and marks tables with boto3
    return redirect(url_for('home'))
 
app.run()
```
 
---
 
## Setup Steps
 
### 1. IAM user
- An IAM user (`AWS_FormProject_User`) is created with AWS Management Console access. No user group is needed, because only one developer works on the project.
- New users start with **no permissions**, so managed policies are attached directly, for example `AmazonEC2FullAccess` and `AmazonDynamoDBFullAccess`.
- After setup, all work is done signed in as this IAM user instead of the root account.
 
> In production, replace the FullAccess policies with least-privilege policies scoped to the specific resources.
 
### 2. EC2 instance
- Launch an EC2 instance to host the Flask application.
- Create a new **key pair** for SSH access.
- Configure the **security group** to allow HTTP/HTTPS traffic to the app (and SSH from your IP only).
 
### 3. Next steps
- [ ] Deploy the Flask app on EC2 and serve it behind a production WSGI server (for example Gunicorn)
- [ ] Create the DynamoDB `student` and `marks` tables and write to them from `/save_data` with `boto3`, using an **EC2 instance role** instead of access keys
- [ ] Lambda function to export the DynamoDB data to S3
- [ ] Glue job to transform the data, with SNS notifications on success or failure
- [ ] Athena tables over the processed S3 data
- [ ] CloudWatch dashboards and alarms
 
---
 
## Key Concepts
- IAM users vs root account; attaching managed policies; least privilege
- EC2 provisioning, key pairs and security groups
- Flask routing and handling form input
- NoSQL data modelling in DynamoDB
- Event-driven, serverless ETL on AWS (Lambda, Glue, S3, Athena)
- Monitoring and alerting with CloudWatch and SNS
 
---
 
## Tech Stack
**AWS**: IAM · EC2 · DynamoDB · Lambda · S3 · Glue · Athena · CloudWatch · SNS  
**Application**: Python · Flask · HTML
 
