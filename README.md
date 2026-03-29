# 🚀 AWS Serverless Web Application

A serverless web application built and deployed on Amazon Web Services (AWS), leveraging a fully managed, event-driven architecture — no server provisioning required.

---

## 🏗️ Architecture Overview
```
User → API Gateway → AWS Lambda → DynamoDB
              ↓
           AWS S3 (Static Hosting)
```

---

## ⚙️ AWS Services Used

| Service | Purpose |
|---|---|
| **AWS Lambda** | Backend business logic via serverless functions |
| **Amazon API Gateway** | RESTful API endpoint management & routing |
| **Amazon S3** | Static frontend hosting & file storage |
| **Amazon DynamoDB** | NoSQL database for user data & app records |
| **AWS IAM** | Role-based access control & permissions |

---

## ✨ Features

- ✅ User authentication & session management
- ✅ Event-driven serverless backend (zero server management)
- ✅ RESTful API with full CRUD operations
- ✅ Scalable NoSQL data storage via DynamoDB
- ✅ Optimised backend performance with Lambda triggers
- ✅ Secure IAM role configuration

---

## 🛠️ Tech Stack

- **Cloud:** Amazon Web Services (AWS)
- **Backend:** Python (AWS Lambda functions)
- **Database:** Amazon DynamoDB
- **API:** Amazon API Gateway (REST)
- **Storage:** Amazon S3
- **Auth:** AWS IAM

---

## 📁 Project Structure
```
aws-serverless-web-app/
├── lambda/
│   ├── create_user.py
│   ├── get_user.py
│   └── update_record.py
├── api/
│   └── api_gateway_config.json
├── frontend/
│   └── index.html
└── README.md
```

---

## 🚀 Deployment Steps

1. Create S3 bucket and enable static website hosting
2. Deploy Lambda functions via AWS Console / CLI
3. Configure API Gateway routes and link to Lambda
4. Set up DynamoDB table with partition key
5. Assign IAM roles with least-privilege permissions
6. Upload frontend to S3 and test end-to-end flow

---

## 📊 Key Learnings

- Designed event-driven architecture eliminating server overhead
- Implemented secure, scalable REST APIs using API Gateway
- Managed cloud permissions using IAM roles and policies
- Optimised DynamoDB queries for low-latency data retrieval

---

## 👩‍💻 Author

**Gursheen Walia**  
B.Tech Biotechnology | Amity University, Noida  
🔗 [LinkedIn](https://www.linkedin.com/in/gursheen-walia)  
📧 gursheenwalia2003@gmail.com
