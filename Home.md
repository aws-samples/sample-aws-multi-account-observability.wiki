# Description
A comprehensive AWS multi-account analytics platform that aggregates, processes, and visualizes cloud infrastructure data across multiple AWS accounts. Built with serverless architecture using AWS Lambda, Aurora PostgreSQL, and Amazon QuickSight. 
It works on publish-subscribe methodology and hub-spoke architecture, a Sender can opt in to send the logs data by running the Cloud formation template on their account.

# Analytics Account
The Analytics account can be set up in 2 different methods that are described below. This can be selected upon running the CloudFormation template.

## Option A: Serverless (Only Lambda)

<div align="center"><img width="1110" height="377" alt="image" src="https://github.com/user-attachments/assets/ade886a5-666c-478a-873f-c53cd056313f" /></div>

Figure 2: Serverless implementation to process the data upon receipt. Recommended lighter datasets.

## Option B: Lambda + EC2 & SSM for the Receiver
 
<div align="center"><img width="1112" height="378" alt="image" src="https://github.com/user-attachments/assets/140f5251-7e46-41b3-8eb8-42df1cf213b1" /></div>

Figure 3: Implementation with a SSM and EC2 to process the data upon receipt. Recommended heavy datasets.


# Sender Account
<div align="center"><img width="1111" height="273" alt="image" src="https://github.com/user-attachments/assets/41a53a90-9325-41a8-8a91-32429e401adf" /></div>

Figure 4: A sender account sending data across to the analytics account

# Pre-Requisites
•	AWS CLI configured with appropriate permissions
•	Python 3.9+
•	Boto3 library for AWS SDK 1.40+
•	AWS account with the following services enabled:
-	Lambda, RDS Aurora, S3, QuickSight
-	IAM, VPC, CloudFormation 
