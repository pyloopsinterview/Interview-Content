0:00: Hey, hi. 
 0:02: Good afternoon. 
 0:02: Good afternoon, Pradeep. 
 0:03: Good afternoon, sweet. 
 0:06: How are you guys doing? 
 0:12: Doing fine. 
 0:12: How are you? 
 0:13: Yeah, I'm good too. 
 0:14: Thanks for asking. 
 0:18: Yeah, I'm waiting for the brain to join the call, yeah. 
 0:25: Heaven. 
 0:26: Hey hi back. 
 0:55: I think you are on mute. 
 0:58: Yeah. 
 1:00: Oh, good afternoon, guys. 
 1:01: Thanks. 
 1:02: Thank you for letting me know I'm on mute. 
 1:04: I'm the one calling. 
 1:05: Yeah, I'm the one on mute. 
 1:08: good afternoon, Saraj. 
 1:09: So thanks for jumping on for our second interview. 
 1:12: I appreciate your time. 
 1:14: We'll be about 30 minutes. 
 1:15: I've included, two of my team members here, Shriram Bairu, who's a, a senior principal software engineer here at Amtrak, and Pradeep Nagarajan, who's a lead software engineer here at Amtrak. 
 1:30: they're my, my primary subject matter experts and leads when it comes to any API development for applications. 
 1:39: if you can give a quick little background on yourself for sure, and and Pradeep, we'd appreciate that. 
 1:45: Yeah, sure. 
 1:46: So, like, I am Soros and like I have around 13 years of experience in software development, cloud engineering, API development, and also technical leadership. 
 1:57: And recently, like I was working as a lead for tech engineer at Liberty Mutual, where I work on an insurance claim processing platform. 
 2:06: So, here, my primary responsibilities include developing and maintaining English APIs using Python and Node JS, integrating with downstream systems, and supporting API modernization like and security remediation initiatives. 
 2:22: And on the like AWS side, I work with services like Lambda, API Gateway for serverless API development, and also like ECS for containerized applications. 
 2:36: And I'm also involved in troubleshooting API failures, analyzing the application logs, identifying, you can say security vulnerabilities, and, implementing fixes to improve application reliability and security. 
 2:51: And like I also work with GitHub for like branching strategies, pull requests and code reviews, along with the AWS code pipeline for automated build, testing, and deployment workflows. 
 3:03: And, overall, like I enjoy working on API architecture, solving complex integration issues, and improving security and reliability. 
 3:13: So, this is pretty much about me, what I have done so far. 
 3:18: OK, thanks, Josh. 
 3:21: we'll be, asking you some questions and it'll be kind of, kind of like a round-robin type of interview. 
 3:25: We'll ask you some questions. 
 3:27: if we're looking away or anything like that, it's probably cause we're, we're taking notes on the side, and, We'll see how far we get with the questions. 
 3:38: try to answer as best as you can, but as concisely as you can, quick and to the point. 
 3:43: that always gives us a good, good knowledge as to whether or not you have a good understanding of, of, the question itself. 
 3:50: All right. 
 3:53: Pradeep, do you want to ask the first question? 
 3:55: Yeah, sure. 
 3:56: So, Saraj, you mentioned that you have worked in lambda. 
 4:00: So what are the program programming languages you have used, in lambda? 
 4:06: Yeah, sure. 
 4:06: So, I have worked on Lambda, like the programming language, like I have mainly used Python, like in Liberty Mutual, like, I primarily work with Python and Node JS for AWS Lambda functions. 
 4:18: Like I use Python for, request validation, the business logic, data processing, and, integrations with the downstream services. 
 4:26: And, I use Nodes as well, like particularly for the rest API integrations and as synchronous processing. 
 4:35: OK, so when you upgrade the node JS version in AWS lambda, so what are the steps that you would follow, to upgrade? 
 4:45: OK, for upgrading the no GS version, like, the steps, like I can follow, like first, I can check the current lambda on time and, identify the target no juice version. 
 4:56: like, I can review the AWS runtime support information and check like whether our dependencies are like any third-party libraries support like the new version or not. 
 5:08: And, secondly, like what I can do, like I can update the runtime configuration in like lambda and review the package. 
 5:16: JSON and log file. 
 5:18: And like if any dependencies are like incompatible, I upgrade them and run the application locally with the target node version. 
 5:28: And also like, I can, like I can also run unit and integration test, like especially around the API gateway integration, request validation, error handling, and like downstream service calls. 
 5:40: So, like, and once the test passed, like I deploy the change to a like a lower environment through our CICD pipeline. 
 5:48: So yeah, and finally I promote the change to the production using a controlled rollout. 
 5:55: OK, great. 
 5:58: Shriram, do you have any follow-ups for that, or do you want to ask one of the other questions? 
 6:05: Oh yes, like, you said, you end up this work experience, Rash. 
 6:11: did you work on, core pipeline world? 
 6:15: yeah, like I have the pipeline. 
 6:17: Yeah, I have developed like I have worked with the co pipeline for like CICD workflows in my current project at Liberty Mutual. 
 6:25: Like we use it to automate the process of like building, testing, and deploying application changes. 
 6:31: Like, if I give you an example, like, like I make, like suppose I make a change to a Python or no JCPI, I push, I push code to the GitHub and raise the full request, and after the code review and merge, like the pipeline gets triggered, and the build stages like installs the dependencies and runs the required checks and tests. 
 6:55: Then the like deployment stays, deploys the application to the like target AWS environment such as the lambda or ECS depending on the service. 
 7:07: OK, so, did you configure by yourself like, Jenkins and, yeah, ICS, yeah, I configured the like and maintained the co pipeline workflows. 
 7:24: You went by yourself, yeah. 
 7:27: Like, if I give a specific like, in the old pipeline, like I have involved in the configuration and the maintaining EWSport pipeline workflows, like, I have worked on, I can say connecting the source repository, configuring the build and test stages, and setting up the deployment workflows for like our applications. 
 7:49: And I also like troubleshoot the pipeline failures, review, review the execution logs, and make the necessary configuration changes, like to run the deployment smoothly. 
 8:05: OK, that's good. 
 8:09: OK. 
 8:12: I'm going to jump into one of the questions. 
 8:16: So Can you walk me through the flow of, an incoming HTTPS request through an AWS pervertless stack? 
 8:26: how do API gateway, AWS Lambda, and like a Dynamo DB securely interact with one another? 
 8:33: OK, OK. 
 8:35: So, like, so let me like explain it with, like example, like, see, basically when a customer submits a claim, the request first comes through the STTPS through the Amazon API gateway, right? 
 8:49: Then I configure the API with TLS authentication and authorization depending on the like application requirements. 
 8:57: for example, like, we can use Amazon, Cognito or JWT authorizer to like validate the caller's identity along with the request validation and, like throttling to like protect the API and, like once the request is authorized, API gateway invokes the appropriate AWS lambda function, and the lambda function like runs RPython or no GS business logic. 
 9:22: And it also like validates the claim data and it checks the required field and performs the necessary business validation like what we are performing. 
 9:32: And like if the function needs to like read or write claim information in the Dynamo DB it uses the, it uses the AWS SDK and for data protection like Dynamo DB encrypts data at like rests and requests to AWS services uses STTPS with TLS in transit. 
 9:54: Like, we also apply the least privileged access, avoid the login sensitivity, customer information, and also how we can use the cloud watch for like operational monitoring. 
 10:08: And finally, what happens like, finally, the lambda returns the result to API gateway which sends the appropriate HTTP status code and, and responds back to the client. 
 10:22: So like, it secures the STTPS communication, authentication and at the API layer and list previous IM permissions between the services. 
 10:36: Pradeep, yeah, I can go with it. 
 10:39: So, Saraj, you mentioned that, you have configured Jenkin Jenkins pipelines are like AWS CICD pipelines, right? 
 10:48: So when you make a commit in GitHub, so how it is connecting to the pipeline? 
 10:53: Like what's the webro configuration or how the pull request would connect to the right pipeline and trigger the CICD automatically. 
 11:06: OK. 
 11:07: OK. 
 11:07: So, like, see what happens is that like in our workflow, like Githa is a source repository like and AWS code pipeline is responsible for like orchestrating the CICD process. 
 11:21: So, basically, there are a couple of ways to trigger the pipeline. 
 11:26: So, for AWS code pipeline, we can configure a GitHub connection to the AWS code connection, like, Once the connection is authorized, we configure the source space with the repository and the branch we want to like monitor and like when a developer pushes a commit to that branch, GitHub generates an event and the connection triggers the pipeline automatically. 
 11:55: like, for example, like, suppose, like I'm working on a no just lambda API, so I create a future branch and make any changes and push the code to like the GitHub, and then, I raise a full request against the development branch, right? 
 12:10: So our branch protection rules like require code review and successful checks before like merging that code. 
 12:18: And once the PR is like approved and merged, the commit, like the commit on the configured target branch triggers the pipeline. 
 12:26: So, basically, the pipeline then runs the build dependency installation or unit test, and like any configured security checks that were present. 
 12:36: So, if those stages like passed it process to like deployment into like the target environment and like. 
 12:46: For Jenkins, like if we are using Jenkins instead, like we configure a bit of webhook, like pointing to the Jenkins endpoint, and Jenkins uses a webhook event and branch configuration to like trigger the appropriate job. 
 13:00: So this is the like process Jenkins follows. 
 13:05: OK. 
 13:08: Mr. 
 13:08: Iram, you have a question. 
 13:10: Yeah, what, what is the difference between AWS Lambda and ECS 48? 
 13:15: OK, so the main difference between both and so when. 
 13:20: And also when would you choose, you know, each of that option. 
 13:25: OK, so see, basically the main difference between, lambda and ACS like is like how we run and manage the application like, like AWS lambda is serverless and event driven. 
 13:36: Like we don't manage servers or containers directly. 
 13:39: Like AWS automatically handles the underlying infrastructure and like it's a good fit for short term tasks, API request, also for event processing and workloads that are running like a response triggers. 
 13:54: And easiest faggot is like also. 
 13:57: I can say also server list in terms of like infrastructure management, but it runs the containerized application. 
 14:04: We package the application into a docker image and define a task with the required CPU right? 
 14:11: also require like appropriate memory, networking, and IM permissions. 
 14:16: So like, If, another important difference is the execution limit, like lambda has a maximum execution time of 15 minutes per invocation, like, whereas, like far which takes like task can run, like, more longer, as I say, like including continuously as a service. 
 14:39: So, I would choose based on like the workload, execution time, traffic pattern, and like how much control the application needs. 
 14:47: So this is my approach to like choose between them. 
 14:53: OK. 
 14:55: OK. 
 14:55: Thanks very much. 
 14:59: Can you tell me a little bit about the difference between synchronous and asynchronous invocations of lambda, and can you give an example? 
 15:07: Yeah, sure. 
 15:08: So synchronous and asynchronous, like the main difference between synchronous and as synchronous lambda invocation is like whether the caller waits for the function to finish executing and receive the result, right? 
 15:21: So in the synchronous invocation, the caller waits for lambda to execute and return a response. 
 15:28: And in like asynchronous invocation, the caller submits the event and lambda accepts it for processing without waiting for the function to finish, and lambda queues the event and process it separately. 
 15:42: And from an, like, from an implementation perspective, like with synchronous invocation, I focus on response time, also timeouts and returning the correct HTTP code. 
 15:55: So this is the main difference between both like. 
 16:04: like, if you, if you want the example, like I can also give the example. 
 16:09: So, should I give that? 
 16:12: No, I, I think that's OK. 
 16:14: We, we can jump over. 
 16:15: go ahead, Pradeep. 
 16:16: You want to ask the next question? 
 16:19: Yeah, sure. 
 16:22: so, AI, so you know what the AI, the modern, cyber threats, right, so we have AI agents targeting API gateways and APIs, right? 
 16:39: It could be public API or like private API. 
 16:42: So how do you safeguard this API? 
 16:45: So for example, if there is a DDYS attack. 
 16:51: Likewise, we have different cyberattacks, right? 
 16:54: How do you safeguard our API in different layers? 
 16:59: OK. 
 17:01: So yeah, like cyberattacks are really frustrating. 
 17:04: So, in this case, for safeguarding our API is like I would approach the API security like in multiple layers because like relying on API gateway is not enough, especially like when we are dealing with automatic attacks or like AI driven agents. 
 17:22: like, at the, like at the e layer, like I would use the AWSWAF with the AWS shield to protect the public APIs against the like malicious traffic and the DDUS attack that you mentioned. 
 17:35: And Here, the WAF allows us to like configure rate-based rules like IP reputation rules, and also manage rules to like block the suspicious request, and she helps protest, like protect against the DUS attack. 
 17:53: for example, like, if an attacker like suddenly sends thousands of requests to our claim, for some reason, like, our claim submission API, right? 
 18:02: So we can detect the abnormal traffic patterns and limit our like or block that, that traffic that are like coming from the attacker. 
 18:10: And at the like API gateway here, I would configure authentication and authorization using the JWT authorizes and also the Amazon Cognito or IM authentication depending on the use cases and like. 
 18:26: I would also configure throttling request validation, payload size limits, and also resource validation and like. 
 18:36: For private APIs, like I would use the private API endpoints with the VPC endpoints and like restrictive resource policies so that the like APIs aren't like exposed to the public internet. 
 18:48: And like the application layer that was like at the application layer inside lambda or like our banking service, like I would will get every input, I would use the parameterized database operation, handle the errors safely. 
 19:05: And also, I'll implement the business level controls. 
 19:09: this is important because like when I'm authenticated AI agent can like, send analysis of like unexpected requests and, the data layer, what I can say like at the like data layer, I would follow list privilege, IM permissions, encrypt the sensitive data, and I can use the secret manager for credentials where it is needed. 
 19:34: So yeah, this would be my approach for protecting the API. 
 19:40: OK. 
 19:42: So how do you also like implement the O? 
 19:46: Or something like mhm hm yeah, I can use the JWT authorizers to like protect the APIs like. 
 19:59: Or like proxy configuration or like forwarding request from API gateway to like the back end service like. 
 20:08: OK. 
 20:10: Thank you. 
 20:12: sure. 
 20:12: And do you want to ask, any more questions? 
 20:16: Yeah, one more last question, if FBI is returning like HTTP 500 others in the production, how would you troubleshoot? 
 20:25: OK, so like in production if API is returning 5 or so, like, first, what I can do like I check the cloud watch logs and metrics to like understand like when the errors started, like how frequently, like they are occurring and whether they are like affecting all the requests or like only specific endpoints and Like, if the API uses API gateway and lambda, like I check the API gateway execution metrics and lambda error counts, duration toing and also the timeout matrix. 
 20:57: And, second, what I can use, like, I can, trace the request through the application, like, for example, like like for example, like in our insurance claims platform at the Liberty Mutual, like what we did like, we What we did, like, we send, like if the claim, like, suppose like if the claim submission API starts returning 500 errors, right? 
 21:23: I checked the lambda logs, for exceptions, input validation issues, also the dependency failures or database connectivity problems. 
 21:32: And, thought, I can also investigate the downstream dependencies such as the database operations and other rest APIs like I check response codes and connection timeouts, IM permissions. 
 21:45: And once like, once I identify the cause, I apply the appropriate fix, like if a recent deployment caused the issue, I would consider rolling back to the like last known good version while maintaining the, that particular API with targeted test and monitor the error rate after the recovery. 
 22:10: OK, thanks so much. 
 22:13: and I'll ask one more question, Raj, and Raj, and then we'll give you some time to ask us questions, OK? 
 22:20: so my question is, how do you handle timeouts when a lambda function calls an external API or database? 
 22:28: OK, so for handling the timeouts, like, what I can use is like, see, basically, when a lambda function calls an external API or a database, I handle timeouts at like multiple levels like to prevent the one slow dependency from affecting the like entire application. 
 22:47: first, what I can like I configure a timeout on the outbound STTP request itself, For example, like, like in a Python lambda, I might use the request library with a, correct timeout of like, 1 2nd or 2 seconds, and, read time out of 5 seconds, right? 
 23:07: This prevents the function from waiting indefinitely, like for, like all the time for the external API. 
 23:14: And, second, like, I configure the lambda functions overall like timeout so it has enough time to like complete its work. 
 23:23: And 3, like, 3, what I can do is like like I can handle the timeout exceptions explicitly like for transient failures, I may use retries with like exponential back off and but I limit the number of retries to avoid like increased traffic during an outays. 
 23:44: for, like, if I give you an example, like, basically in our like insurance claims platform, like suppose a claim submission lambda calls or downstream service and that service takes like too long to respond, right? 
 23:58: So, like I would log the timeout with a, correlation ID, stop the waiting after the configured limit, and return on the control error or use an asynchronous workflow if the business process allows it. 
 24:13: And also like one important consideration is that like like a timeout doesn't necessarily mean that like downstream operation is entirely failed. 
 24:24: The service might have like processed the claim but failed to return a response, right? 
 24:29: So for operations like that create or update claims, I can use the, I can use. 
 24:35: One, what was like I can use the, I can put in the keys or like another deduplication mechanism to like prevent the like prevent the duplicate processing during the retrace and finally last like I can monitor lambda duration, or timeout counts and downstream latency. 
 24:52: So, and also cloud watch and configure the alarms so we can identify the recurring issues before like it becomes a larger production problem. 
 25:05: Thank you. 
 25:07: I'll give you a little time. 
 25:08: We have 5 minutes left. 
 25:09: So do you have any questions from your side that we can answer for you? 
 25:14: like, one question that comes in my mind right now, like, what would be the, like, my roles and responsibilities, like if I get hired for this role, like, the, on the, mainly on the EPI security or like. 
 25:28: I just wanted to like more details on that. 
 25:32: Yeah, yeah, so, good question. 
 25:35: So, yes, the, the answer is yes. 
 25:37: So we, we'd be looking at really supporting Pradeep and Shara. 
 25:42: We, we need another resource. 
 25:45: software development. 
 25:46: We need to, all of our existing APIs are, are remaining up to date with latest runtime, any security vulnerabilities are taken care of, so on and so forth. 
 25:58: and that would be the, the. 
 26:01: You'll hear, but then the long-term role would be involvement in future development. 
 26:06: So that could be enhancing existing APIs or developing brand new APIs for the projects and the needs, bring us to. 
 26:16: but yeah, from the immediacy, it's looking at our existing repositories and, and GitHub ensuring that. 
 26:24: you know, the repositories are, are clean and everybody understands and are documented well and, working on any type of remediations that are out there, immediately. 
 26:35: OK, yeah, like, documentation is like really an important thing like, and that totally makes sense, like, and honestly, that aligns well with the kind of work I'm doing at the Liberty Mutual, like I have done in Liberty Mutual, and I have been involved in the APM modernization, security vulnerababilities, remediation, and the dependency updates and production issues like resolution. 
 26:58: So yeah, that totally aligns with me. 
 27:00: And one another question like that like what would be the like in next interview process from here like if you could tell me that. 
 27:12: Just do the last interview assuming we don't have a difference of opinion. 
 27:18: So it's gonna, I mean, ultimately it's my decision, but Schrier and myself viewing all the candidates internally. 
 27:27: there's not currently planned another interview after this. 
 27:32: we would be making a decision based off this round of interviews. 
 27:35: So we have a few more interviews still and then based off that, we'll, we'll be making a decision. 
 27:41: Oh, that's great. 
 27:43: So yeah, like that's all I have like. 
 27:50: I'll, I'll let Pradeep or Shriram, if they have any closing questions or comments, that we didn't cover, please, feel free to. 
 27:58: Pradeep, go ahead. 
 28:01: No, I don't have any questions, right, good. 
 28:03: OK, good on your side. 
 28:04: Shriram, do you have anything from your side? 
 28:06: , not bad. 
 28:09: I'm good. 
 28:10: Thank you. 
 28:10: OK. 
 28:11: Well, thank you so much, Taraj. 
 28:13: if you don't have anything else, we'll conclude the interview. 
 28:18: we'll be continuing through the rest of this week with additional interviews, and then, hopefully by Friday, if not Monday, we'll make a decision and if if that decision is you, we'll reach out to your, You're a contractor. 
 28:34: OK, thank you so much, Dan, and thank you, Shriram and everyone like Pradeep, for your time today. 
 28:39: I really appreciate the opportunity to learn more about the team and the API platform in Gmail. 
 28:44: So yeah, it was really great talking with you. 
 28:47: You as well. 
 28:47: Thank you, Raj. 
 28:49: Bye. 
 28:49: Thank you so much. 
 28:50: Bye bye. 
 28:50: Thank you. 
 28:51: Yeah. 
