You mentioned Lambda and SQS. If a message is being processed by Lambda but some messages are being processed twice, how would you deal with that situation?
If the application that Lambda is trying to communicate with doesn’t exist, has failed, or is currently not working, how would you handle that?
How big should one Lambda function ideally be?
Have you worked with DynamoDB?
Something works well in testing but becomes slow in production because of higher traffic. How would you investigate the performance issue?
What if 80% of the requests are using the same partition key in DynamoDB? What would you do?
Have you worked with EventBridge?
If there are hundreds of events going through EventBridge and multiple downstream systems and consumers, how would you make sure every event reaches the appropriate consumer?
Have you worked with AWS Application Migration Service (MGN)?
What was the scenario where you used MGN?
If you have 100+ VMs running on-premises and the customer wants to move them to AWS with minimum downtime, how would you migrate them using MGN?
How would you approach that migration as an architect/developer rather than just giving a theoretical conference-room approach?
If the VMs belong to different countries—for example, 20 VMs from Europe—and European data must remain in Europe, how would you automate the migration and make sure country/region-specific requirements such as GDPR are followed?
Do you have experience with Oracle?
Do you have experience specifically with Oracle Exadata?
Do you have experience with AWS networking, security groups, and ENIs?
Are you comfortable troubleshooting networking issues involving TCP and ports?
How would you troubleshoot an application connectivity issue and determine whether it is an application issue or a network connectivity issue?
Do you have experience with Terraform?
How have you used Terraform for infrastructure provisioning and deployment in AWS?
What do you mean by reusable Terraform infrastructure? For example, if you have 50 Terraform resources in a large file and want to reuse part of that infrastructure, how would you do it?
Do you have experience with Copilot?
(The interviewer was referring to Microsoft/Git-related Copilot usage.)
Do you have experience with the specific tool/technology they mentioned around “Cairo”?
You indicated that you don't have direct experience with it but could become familiar with it quickly.
How comfortable are you with Python?
If a developer puts AWS access keys directly into Python code, how would you handle that?
Do you know Boto3?
If access keys are hardcoded in Python code, would you use IAM roles and permissions instead?
 