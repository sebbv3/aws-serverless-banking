[Serverless Banking Architecture.drawio](https://github.com/user-attachments/files/35713704/Serverless.Banking.Architecture.drawio)
# AWS Serverless Banking Architecture

## Project Overview
Designed a secure, scalable, and cost-efficient serverless banking application for approximately 500 customers.

The application supports account authentication, balance checks, deposits, withdrawals, and transaction history.

## AWS Services
- **API Gateway:** Secure HTTPS API endpoints.
- **Cognito:** User authentication.
- **Lambda:** Banking operations and business logic.
- **DynamoDB:** Account balances and transaction records.
- **IAM & KMS:** Access control and encryption.
- **CloudWatch & CloudTrail:** Monitoring and auditing.

## Architecture & Data Flow
Customer → Cognito → API Gateway → Lambda → DynamoDB → Response

API Gateway validates authentication tokens. Lambda verifies account ownership and processes requests. DynamoDB transactions and conditional writes protect balances from concurrent updates and insufficient-funds withdrawals.

## Security & Reliability
- HTTPS, encryption at rest, and least-privilege IAM.
- Serverless scaling and managed high availability.
- Idempotency keys prevent duplicate transactions.
- CloudWatch alarms, error handling, and controlled retries.

## Cost Optimization
Pay-per-use Lambda and API Gateway, DynamoDB on-demand capacity, and no EC2 servers to maintain.

## Future Improvements
Implement and test the application, configure database recovery, add AWS WAF, and strengthen financial auditing.

## Conclusion
This proposed architecture provides a secure, scalable, and cost-efficient foundation for a serverless banking application.

<img width="2287" height="1149" alt="Serverless Banking Architecture drawioscreenshot" src="https://github.com/user-attachments/assets/c4edfbce-0bd4-408a-8376-852d0ea9fc47" />

