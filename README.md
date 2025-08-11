# oddball-code-challenge-repo-1754938283377

```markdown
# Coding Challenge

## Problem Description
You are tasked with creating a simple CI/CD pipeline using GitHub Actions that automates the deployment of a sample application to AWS. The application is a basic web server built with Node.js that serves static content. You will also need to create and configure an AWS infrastructure using Terraform and write an Ansible playbook to deploy the application to an ECS cluster. 

In addition, you need to ensure that the pipeline includes steps for building the Docker image, running tests, and deploying the application. The code should be well-structured, and all components should be documented. While working on this challenge, you will encounter some intentional bugs in the starter code files that you will need to identify and fix.

## Requirements
1. **GitHub Actions**: Create a CI/CD workflow that:
   - Builds the Docker image for the application.
   - Runs unit tests.
   - Deploys the application to an ECS cluster.
   
2. **Terraform**: 
   - Set up an AWS environment including VPC, ECS cluster, and necessary IAM roles.
   - Ensure that the infrastructure is provisioned correctly and can be deployed through the CI/CD pipeline.

3. **Ansible**: 
   - Write an Ansible playbook that:
     - Pulls the Docker image from ECR.
     - Deploys the application to ECS.
     - Configures the load balancer for the ECS service.

## Technical Specifications
- **Programming Language**: JavaScript for the Node.js application.
- **Infrastructure as Code**: Terraform
- **Configuration Management**: Ansible
- **Containerization**: Docker
- **Version Control**: Git (using GitHub)

## Evaluation Criteria
- Functionality: The application should run successfully in the AWS environment.
- Code Quality: The code should be clean, well-structured, and adhere to best practices.
- Documentation: Clear instructions for how to set up and run the CI/CD pipeline, Terraform, and Ansible.
- Bug Fixing: The ability to identify and fix bugs in the provided starter code.

## Submission Instructions
1. Fork the provided GitHub repository containing starter code.
2. Complete the CI/CD pipeline, Terraform setup, and Ansible playbook as described above.
3. Fix any bugs you encounter in the starter files.
4. Push your completed code to your forked repository.
5. Create a pull request to submit your solution for review.

## Starter Code Files

### 1. `Dockerfile`
```dockerfile
# Dockerfile for Node.js web server
FROM node:14

# Create app directory
WORKDIR /usr/src/app

# Install app dependencies
COPY package*.json ./
RUN npm install

# Bundle app source
COPY . .

# Expose port 8080
EXPOSE 8080

# Start the application
CMD ["node", "server.js"]
```

### 2. `server.js`
```javascript
const http = require('http');

const hostname = '0.0.0.0';
const port = 8080;

const server = http.createServer((req, res) => {
    res.statusCode = 200;
    res.setHeader('Content-Type', 'text/plain');
    res.end('Hello World\n');
});

server.listen(port, hostname, () => {
    console.log(`Server running at http://${hostname}:${port}/`);
});
```

### 3. `main.tf`
```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_ecs_cluster" "main" {
  name = "my-cluster"
}

resource "aws_ecs_task_definition" "app" {
  family                   = "my-app"
  container_definitions    = jsonencode([{
    name      = "my-container"
    image     = "my-docker-image"
    cpu       = 256
    memory    = 512
    essential = true
    portMappings = [{
      containerPort = 8080
      hostPort      = 8080
    }]
  }])
}
```

### 4. `deploy.yml`
```yaml
name: CI/CD Pipeline

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v2

      - name: Build Docker image
        run: docker build -t my-docker-image .

      - name: Run tests
        run: npm test # Assume you have a test script in package.json

      - name: Deploy to AWS
        run: |
          terraform init
          terraform apply -auto-approve
```

### 5. `playbook.yml`
```yaml
- hosts: localhost
  tasks:
    - name: Pull Docker image
      docker_image:
        name: my-docker-image
        source: pull

    - name: Run the container
      docker_container:
        name: my-app
        image: my-docker-image
        state: started
        ports:
          - "8080:8080"
```

Good luck, and happy coding!
```