# Study Assistant - RAG System

A comprehensive Retrieval-Augmented Generation (RAG) system built with AWS cloud services to provide intelligent study assistance through document analysis and AI-powered responses.

## 🚀 Features

- **Document Processing**: Automated document ingestion and indexing pipeline
- **Intelligent Search**: Vector-based semantic search using OpenSearch
- **AI-Powered Responses**: Context-aware answers using SageMaker models
- **User Authentication**: Secure user management with AWS Cognito
- **Real-time Chat Interface**: Interactive chat interface for study assistance
- **Query History**: Persistent storage of user interactions
- **Scalable Architecture**: Cloud-native design with auto-scaling capabilities

## 🏗️ Architecture

![Architecture Diagram](Architecture_Diagram.png)

The system follows a microservices architecture with the following components:

### Frontend (React + Vite)
- **Technology Stack**: React 19, Vite, AWS Amplify
- **Features**: User authentication, chat interface, responsive design
- **Deployment**: Containerized with Docker and Nginx

### Backend Services
- **OpenSearch**: Vector database for semantic search and document storage
- **SageMaker**: ML models for text generation and embeddings
  - Text Generation: Google Flan-T5 model
  - Embeddings: Sentence Transformers (all-MiniLM-L6-v2)
- **DynamoDB**: NoSQL database for user query history
- **Lambda Functions**: Serverless processing for indexing and RAG pipeline

### Infrastructure (IaC)
- **AWS CloudFormation**: Infrastructure as Code templates
- **VPC & Security**: Isolated network with proper security groups
- **Load Balancing**: Application Load Balancer with auto-scaling
- **Monitoring**: CloudWatch integration for observability

## 🛠️ Technology Stack

### Frontend
- React 19.1.0
- Vite 6.3.5
- AWS Amplify 6.15.0
- React Router DOM 7.6.1

### Backend
- AWS OpenSearch Service
- Amazon SageMaker
- AWS Lambda
- Amazon DynamoDB
- AWS Cognito

### Infrastructure
- AWS CloudFormation
- Amazon VPC
- Application Load Balancer
- Auto Scaling Groups
- AWS IAM

## 📋 Prerequisites

- AWS CLI configured with appropriate permissions
- Node.js 18+ and npm
- Docker (for local development)
- AWS Account with access to required services

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone <repository-url>
cd RAG
```

### 2. Deploy Infrastructure

Navigate to the IAC directory and deploy the CloudFormation templates:

```bash
cd IAC

# Deploy VPC and networking
aws cloudformation deploy --template-file vpc-template.yaml --stack-name study-assistant-vpc

# Deploy security groups and IAM roles
aws cloudformation deploy --template-file security-template.yaml --stack-name study-assistant-security

# Deploy backend services
aws cloudformation deploy --template-file backend-template.yaml --stack-name study-assistant-backend

# Deploy EC2 and load balancer
aws cloudformation deploy --template-file ec2-alb-asg-template.yaml --stack-name study-assistant-compute
```

### 3. Deploy Lambda Functions

```bash
cd ../Lambda

# Deploy indexing pipeline
aws lambda update-function-code --function-name study-assistant-indexing --zip-file fileb://indexing_pipeline.zip

# Deploy RAG pipeline
aws lambda update-function-code --function-name study-assistant-rag --zip-file fileb://rag_pipeline.zip
```

### 4. Setup Frontend

```bash
cd ../study-assistant-ui

# Install dependencies
npm install

# Configure AWS Amplify
# Update aws-exports.js with your AWS configuration

# Build and deploy
npm run build
docker build -t study-assistant-ui .
```

### 5. Configure Environment Variables

Create a `.env` file in the frontend directory:

```env
REACT_APP_API_ENDPOINT=<your-api-gateway-url>
REACT_APP_OPENSEARCH_ENDPOINT=<your-opensearch-endpoint>
REACT_APP_SAGEMAKER_ENDPOINT=<your-sagemaker-endpoint>
```

## 📖 Usage

### Document Upload
1. Navigate to the study assistant interface
2. Upload study materials (PDF, DOCX, TXT)
3. The system automatically processes and indexes documents

### Chat Interface
1. Ask questions about your study materials
2. Receive AI-generated responses based on document content
3. View conversation history and relevant document snippets

### User Management
- Register new accounts
- Verify email addresses
- Secure login/logout functionality

## 🔧 Configuration

### AWS Services Configuration
- **OpenSearch**: Configure domain settings and access policies
- **SageMaker**: Set up model endpoints and instance types
- **Lambda**: Configure function timeouts and memory allocation
- **DynamoDB**: Set up table capacity and backup policies

### Security Settings
- VPC isolation with private subnets
- Security groups for service-to-service communication
- IAM roles with least privilege access
- Cognito user pool configuration

## 📊 Monitoring and Logging

- **CloudWatch Logs**: Centralized logging for all services
- **CloudWatch Metrics**: Performance monitoring and alerting
- **X-Ray**: Distributed tracing for request flows
- **OpenSearch Dashboards**: Search analytics and performance metrics

## 🚀 Deployment

### Production Deployment
1. Update CloudFormation templates with production values
2. Deploy to production AWS account
3. Configure custom domain and SSL certificates
4. Set up monitoring and alerting

### CI/CD Pipeline
- GitHub Actions for automated testing
- AWS CodePipeline for deployment automation
- Infrastructure testing with AWS CloudFormation Guard

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Guidelines
- Follow AWS best practices
- Use Infrastructure as Code for all resources
- Implement proper error handling and logging
- Write comprehensive tests for new features

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- AWS for providing cloud infrastructure services
- Hugging Face for pre-trained models
- Open source community for various libraries and tools

---

**Note**: This project is part of CSCI5411 coursework and demonstrates advanced cloud computing concepts and RAG system implementation.
