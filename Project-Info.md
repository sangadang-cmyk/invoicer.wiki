### Purpose
Create an service where other services can create invoices for users. Invoices are requests for a particular action (right now, the system only supports file uploads). When the user uploads the file, the system should validate the file and check the file for viruses before moving it to permanent storage.  

#### Business Use cases
- As an external service, I can create/update/delete an invoice
- As an external service, I can view my invoices
- As a user, I can login to the system
- As a user, I can view invoices assigned to me
- As a user, I can complete invoices by uploading files
- As a user, I can receive email notifications for invoices
### Technologies
- Server-side: Spring Boot 4.0.0-M1, Java 25
- Persistence: AWS S3, AWS DynamoDB
- Authentication: AWS Cognito
- Logging: AWS CloudWatch
- Secrets Storage: AWS Systems Manager
- Deployment: AWS ECS on Fargate via ECR, EC2 (developer console), GitHub Actions
- Notifications: AWS SNS
- Misc: AWS Lambda, Cucumber (Testing), Spring Boot Admin
- Frontend (deployed but unfinished): React


