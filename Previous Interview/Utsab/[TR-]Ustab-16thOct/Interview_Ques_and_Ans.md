0:02: Am I? 
 0:04: Good afternoon. 
 0:07: Very good afternoon. 
 0:08: Can we start now? 
 0:09: Yeah, we can. 
 0:11: So before that, could you please little bit about yourself, yours and you are? 
 0:20: Yeah, sure. 
 0:21: So like, I am Us supportive and like I have around 14 years of experience in the software development, primarily focused on the Python, Go and full stack engineering also, the distributed systems and AWS cloud technologies and like currently, I am working with Health First as a lead full-step Python developer. 
 0:41: And we are like, I am involved in the developing and supporting healthcare applications that requires a secure and scalable or back-end services. 
 0:50: So, here, like my responsibilities include the designing the rest APIs, also the microservices, and also implementing the business logic and working with the cross-functional teams to like deliver, you can say reliable applications. 
 1:05: And on the back end, like, I primarily work with the Python for API development, the data processing, and also the business workflows, and I also have experience with Go, particularly like from performance sensitive services and concurrent processing. 
 1:22: And like, If I give you an example like from my project, like in a healthcare workflow, like when an application needs to retrieve or update the patient-related information. 
 1:34: So here the backend service validates the request, then it checks the authorization, it interacts. 
 1:41: With the appropriate data source and also it coordinates with the downstream systems, OK? 
 1:48: So, what I do is like I focus on making these workflows reliable by implementing the appropriate timeouts and the retries also the logging and error handling. 
 1:59: And from the clouds and deployment perspective, like I have experience with the AWS, Docker, and also CICD pipelines. 
 2:07: And I also do have experience with the Kuberness-based, like involvement, such as the Amazon ETS. 
 2:14: And, along with the like development, I contribute to the technical discussions, the code reviews, troubleshooting, and also mentoring engineers. 
 2:22: So, yeah. 
 2:24: And I have also nowadays exploring the AI assisted development tools to like improve my coding efficiency, testing and writing documentations while like ensuring that generated code is like properly reviewed and meets the security standards. 
 2:39: So, yeah, this is a little bit about me. 
 2:50: Are you there? 
 2:51: OK. 
 2:52: yeah. 
 2:56: you know What is your favorite? 
 3:04: yeah, like, see, basically, in my current project, like what I do is like I'm working with Health First, as I said, like on the healthcare application that supports, like patient-related workflows and integrations with enterprise systems. 
 3:18: So, here, like my primary responsibility is the backend development using the Python, where I build rest APIs, I implement the business logic, and I also integrate data. 
 3:28: Services and coordinate with the communication between the downstream services. 
 3:34: So basically, in this application, like when a healthcare application needs to retrieve or update the patient information, OK, so the back end validates the incoming request. 
 3:46: It checks the authorization and it process like it processes the appropriate data source or the external device. 
 3:54: And what I do is like, I also focus on handling failures through like proper, like exception handling or the timeouts, and structured logging. 
 4:04: So, from the architecture side, like, we work with a microservice oriented approach where Like services communicate through the APIs and as synchronous messaging with appropriate, OK? 
 4:15: And I am also involved in like the cloud deployment practices using the AWS, Docker, and also CICD and Kubernets-based environments and like, yeah, that's about my vision project like what I am doing here. 
 4:41: Yeah, and I wanna do it? 
 4:46: you are on mute, Sanjay. 
 4:51: Bluetooth mode off mode. 
 4:58: yeah, now you are audible. 
 5:02: What is the distributed system? 
 5:04: The distributed system, right? 
 5:05: OK, so see, basically, the distributed systems are like different applications, I can say like that, it is like architecture where multiple independent services or components work together to deliver a single business functionality rather than like having everything inside one application. 
 5:26: So, as I said, like in my current health health first project like We work with healthcare applications where different services handle different responsibilities, OK? 
 5:36: So basically one service might handle patient-related information, another might manage appointment workflows, and another might communicate with the external healthcare systems. 
 5:47: So these services communicate with each other through the HDPIs or the asynchronous messaging, depending on the requirement. 
 5:54: OK, OK. 
 5:55: So what are, what are the challenges? 
 5:57: OK, telling the face when using the distinctive system. 
 6:02: Yeah, like, how there are a little challenges while managing the distributor systems. 
 6:08: So, the first one I can remember is the network failures, the service availability, also the data consistency, latency, and troubleshooting. 
 6:16: So, one common challenge is the service failure, OK? 
 6:20: Suppose like, our Python API calls are downstream healthcare service. 
 6:24: But that service is temporarily unavailable. 
 6:27: So what happens in that situation is like, like, I handle the failure using proper timeouts, exception handling and control retries. 
 6:37: So like we don't retry like in the, like for multiple times because like that can put additional pressure on already struggling services. 
 6:46: And the second service like is the data consistency. 
 6:50: So if a workflow updates information across multiple services, so we need to make sure like the services don't end up like with conflicting data. 
 7:01: And the third challenge that I can like, as I said, like performance and the latency, OK? 
 7:06: So if a request depends on multiple downstream service, so the overall response time can like increase. 
 7:13: So to address this issue, like we look at the API performance, the database queries, connection handling, and also like some operations that can like process as synchronously. 
 7:25: So yeah. 
 7:29: What is the capsule? 
 7:31: capturing, right? 
 7:34: your voice is like, very low, yeah, so, yeah, see, basically cap serum is a like concept in the distributive systems like C stands for like the C for the consistency, A for the availability, and T for I can say like the the partition tolerance. 
 7:54: I'm not, I'm not asking that. 
 7:56: What did that mean? 
 7:56: What, what is the state. 
 8:00: So, see, what is like cat when we talk about the system state like we mean the current data stored in the system and whether like all nodes have the same update information like, let, let's say we have two service instances, OK? 
 8:18: Node A and node D. 
 8:19: So both making like, I can say like a patient-related data. 
 8:24: So initially, both needs, both nodes have the same information, right? 
 8:29: Now, suppose node A updates a patient's status. 
 8:32: From pending to like approved, right? 
 8:34: So if like if node B hasn't received that update yet, the two nodes have like different states. 
 8:41: So in this case, like if we have a network partition between them, then node B cannot like communicate with node A to get the latest update. 
 8:50: So. 
 8:51: We have here a choice, like we can prioritize consistency and prevent Node B from like processing certain requests until it can like verify the like latest data, OK? 
 9:03: Or we can prioritize like availability and allow Node B to like respond using its local data. 
 9:09: Which might be like stable. 
 9:11: So, and like, yeah, the state is like essentially the curated data and its value across the distributed nodes and CA helps us understand what happens to the consistency and availability when those nodes cannot communicate. 
 9:26: So yeah. 
 9:30: What is the difference between strong consistency and elitism? 
 9:34: OK, so, see, the main difference between is like strong consistency means that like after a successful ride, subsequent reads return the latest value, OK? 
 9:46: For example, like if we update our patient's status from pending to approved, as I said, so the next red must reflect the approved status. 
 9:55: Like under the strong consistency guarantee and weak consistency provides fewer guarantees about when an update becomes visible to other nodes. 
 10:06: So a read might return an older value and the system doesn't necessarily guarantee that all nodes will converse within a specific time. 
 10:16: So yeah. 
 10:21: I Can you explain the consistency model? 
 10:29: The consistency model, right? 
 10:31: Yeah. 
 10:32: OK. 
 10:33: So, a consistency model basically defines like how and when updates to, like updates to data become visible to different users or services in the distributed systems, right? 
 10:46: So, in distributed systems, like we often have multiple services or database replicas. 
 10:53: So the important question is like when our service updates some data, when will the other services like see the updated data? 
 11:01: And like there are a few common consistency models like strong consistency that reflects the latest committed ride and eventually like that occur and replication succeeds. 
 11:15: Like casual consistency ensures that casually related operations are absorbed in the correct order. 
 11:22: So, the key is like the balancing data correctness, availability, and latency. 
 11:29: Also the scalability based on like what the application actually needs. 
 11:55: And yeah, I have worked on the fault tolerance. 
 12:01: So let's take down what is the fault dollars in distributions. 
 12:06: OK, fault tolerance in distributed systems, right? 
 12:08: So, basically, like fault tolerance occurs like in distributed system, like means designing an application so that like even if one service or like server or the network components fails, the overall system continues to function without a complete. 
 12:24: Outage, right? 
 12:25: So at the application level like we implement timeouts, retries with exponential backoff, the circuit breakers and proper exception handling. 
 12:36: So we also use like asynchronous messaging where appropriate to like avoid tightly coupling services. 
 12:43: And like at like at the infrastructure level, like we can use Q1ities on AWS EKS where like multiple pod replicas, the reginess and like Ligness probes are like automatically restart and help to improve the availability, right? 
 13:01: And we also like use structured logging and monitoring to like identify failures quickly. 
 13:08: So, yeah. 
 13:11: So then what is the difference between time out we try and. 
 13:16: OK. 
 13:17: So, difference between timeout, retries, and success, like timeout basically means we stop waiting for a service after like predefined period, OK? 
 13:27: For example, like, like, like if a healthcare service calls another service to retrieve, patient information and it doesn't respond within 3 seconds, the request timeout happening, OK? 
 13:39: And retry means like we try to request again if it fails due to a temporary issue, OK? 
 13:45: Such as like network error or a temporary service unavailability. 
 13:49: And I would use a limited number of retries and exponential backoff, so like we don't overload the the downstream services. 
 13:57: And success means the request completed successfully and we received the expected response such as the patient information we requested. 
 14:05: So yeah, this is the main thing about the success rate right and. 
 14:12: And what is the circuit breaker circuit breaker, right? 
 14:16: OK, so circuit breaker is like what I can say like circuit breaker is a design pattern like we're using distributed systems to prevent repeated calls to a service that is like already failing or like responding very slowly. 
 14:32: So, like, we use a circuit breaker like with, I can say like 3 states, like closed state, that means requests are allowed normally. 
 14:42: If failures cross a configured threshold, the circuit like opens and like we temporarily stop sending request to that service, right? 
 14:50: And after a waiting period, like, like, after a waiting period, it moves to the half-open stage where we allow a few states, like few test requests, and if those requests succeed, the circuit closes again, and if they fail, it opens again. 
 15:06: So this is, this was the circuit breaker. 
 15:09: One. 
 15:16: So what did happen when the half opened? 
 15:19: Half open and closed. 
 15:21: can you please come and like, I'm not able to hear you properly. 
 15:27: What what the statement is half open half open, right. 
 15:30: OK, so like half open is basically what I say like when our downstream service fails repeatedly, the circuit breaker moves to the open state and stops sending requests to that service, right? 
 15:44: And after a complete waiting period, like it moves to the half-open state where like, in half-open state, like we allow a limited number of test requests, like to check, like to check whether the downstream service has like recovered or not. 
 15:59: And like. 
 16:01: If those requests succeed, we move back to the closed state, as I said, like, and resume the normal traffic. 
 16:07: And if they fail, like we again move back to the open state and wait for, like, wait before trying again. 
 16:14: So yeah, basically, half open means like we are testing whether the failed service is like healthy enough to like receive normal traffic again or not, without like immediately sending all the requests to it. 
 16:28: So what is the difference between fail over and low? 
 16:32: The difference between fieldover and the load balancing. 
 16:35: Yeah, sure. 
 16:36: Like failover and load balancing are two important concepts for like, I can say like maintaining high availability in the distributed systems, right? 
 16:45: Faillover means automatically switching traffic to a like. 
 16:50: yeah, like failover means automatically switching traffic to a heavy backup instance when the primary instance or servers, service fails, right? 
 17:00: So the main goal is to like maintain availability during the failures and load balancing, that means like Like incoming request across multiple healthy instances, so that no single instance becomes overloaded. 
 17:13: And it helps improve performance, the scalability and availability. 
 17:19: So, yeah. 
 17:20: This is the load balancing and the fee. 
 17:24: Are you able to see the, codeine? 
 17:27: yeah, like, yeah, I can see. 
 17:30: So there are 2 questions. 
 17:32: Can you send up one did I put up this first question. 
 17:36: Just calling and missing function executed immediately like. 
 17:44: Like, the output will be print, like here, the, it will print white. 
 17:53: And what are the question number 2, let me see. 
 18:01: He doesn't it always rings. 
 18:04: That's normal. 
 18:14: Like, the output will be 1 and 2 for this actually. 
 18:25: OK. 
 18:28: right or not. 
 18:30: OK, for 3rd 1 or 1st or 2nd 1. 
 18:35: A second, for a second, yeah. 
 18:41: This. 
 18:46: Let me. 
 19:17: I didn't start from. 
 19:21: I will put the Ay card. 
 19:24: No, no, don't, no need to write the entire ques question. 
 19:27: Just write the output only. 
 19:29: It's a strong and the output only, right? 
 19:32: let me know. 
 19:34: Or Tell them that. 
 19:37: Good. 
 19:47: And like they. 
 19:49: Hello. 
 19:58: Tell me what you went to. 
 20:00: Yeah, I don't know what happens like the-huh. 
 20:04: Yeah, let me write the code first, right. 
 20:09: Just write them out. 
 20:10: Yeah, sure. 
 20:12: Do, are you asking for this? 
 20:16: Yeah, definitely, yeah. 
 20:18: OK, and for this like 1 and 2, that was about, I said. 
 20:28: let me select the Python. 
 20:30: What about the question? 
 20:32: yeah, let me see. 
 20:34: 1 and 3, 1 and 2, and let me. 
 20:38: yeah, a question for you. 
 20:40: Let me see what. 
 20:43: notice something Oscar can get so and what I see. 
 20:49: and just OK. 
 21:10: I think so. 
 21:13: Like, yeah, for this output would be like, first it will print the mail. 
 21:18: Then it will print, let me write, I can write it. 
 21:23: First, it will print me, then it will print the start one. 
 21:28: 1, then it will bring the 2. 
 21:32: And that, then after, it will print and one, OK? 
 21:37: And. 
 21:39: One, and then in last, last, it will print N2. 
 21:46: And yeah, this is the job. 
 21:51: Can fix it. 
 21:58: so. 
 22:01: I have written all the output that is will print. 
 22:06: Can you, I have, can you copy to the question and run, run the phone. 
 22:11: A copy paste only the question, right, let me. 
 22:17: -hum. 
 22:19: Copy the question from code from question to the in the Python window. 
 22:25: Right, and then I repeat this. 
 22:29: OK, sure, let me try. 
 22:33: come to, Yeah. 
 22:37: No. 
 22:38: Mhm. 
 22:46: Like copy pasting is not allowed, I think. 
 22:48: That's why I can't paste. 
 22:53: I'm trying, like, see, I'm coughing up, but, I can't paste you here. 
 22:59: Should I write that? 
 23:07: Hello. 
 23:20: But you know, like, I'm saying that copy pasting is not allowed here, so that's why I can't paste that. 
 23:28: Code here in the let me do that yeah. 
 23:36: yeah yeah. 
 23:40: No No, still not, still I can't. 
 23:47: Oh OK. 
 23:49: Yeah, now I can, yeah, there's. 
 23:53: let me. 
 23:54: Comf there and. 
 23:59: Yeah. 
 24:00: There is main 12, and 1 and 2. 
 24:05: This was the tools that I said. 
 24:12: I have you opened the AWS, right? 
 24:14: Yeah, I have opened AWS. 
 24:19: So what are the services in this decision? 
 24:22: Like I have used multiple AWS services, like I have used EC2, I have used like EKS for like Tubbernets-based containers. 
 24:31: I work with S3 and serverless like workloads. 
 24:34: I also like understand the SQS and SMS for the all synchronous messaging and even given communication between like services. 
 24:42: And like I work with IM for like access control, cloudwatch for the logs and monitoring, and infrastructure as opposed to using tools such as like AWCDK and the cloud formation. 
 24:55: And yeah, I also like work with the Docker and CICD pipelines to like automate applications based like testing and deployments. 
 25:03: So yeah, I have used these kind of like services. 
 25:06: So what, what is the difference between lightness, readiness and startup in PTS? 
 25:12: OK, so it, I couldn't like, hear like, can you, could you please come again like you were asking about the diff like difference between startup and ECS? 
 25:30: Could you please come again, like, what was your question? 
 25:41: I it. 
 25:45: Hey, like, could you please come again? 
 25:48: What was the question? 
 25:48: Like, I missed it. 
 25:55: You're not, actually. 
 26:02: Now it's fine. 
 26:03: Yeah, now it's fine. 
 26:05: Let me open the IKEA. 
 26:07: Yeah, I have worked on ETS also. 
 26:11: So what is the difference between liveness, readiness, and probes liveness, redness, and probes, right? 
 26:20: OK. 
 26:21: So see, in EKS like liveness probe is the like it tells like is the application still running correctly or not, like, so a liveness probe checks whether the application is alive and like functioning correctly. 
 26:35: So if it repeatedly fails, Kubernes like can restart the container. 
 26:40: And readiness probe tells us like is the application ready to receive traffic or not. 
 26:45: So, like a readiness probe checks like whether the application is ready to like handle incoming request. 
 26:52: So if it fails, the tubbernes resolve the port like from the radi end points, using the traffic routing. 
 27:00: But like, like it doesn't necessarily restart the container. 
 27:05: And the startup pro, like it tells us like has the application finished starting up or not? 
 27:13: Like, like it checks whether an application has completed its initial startup. 
 27:19: It is particularly useful for applications like the, that takes longer to initialize. 
 27:24: So, yeah. 
 27:28: What is the difference between request and limits in Cubs? 
 27:33: OK, so the difference between request and limits, basically. 
 27:38: Request and limits defines like how much CPU and memory a container needs and like how much it is allowed to use, right? 
 27:46: So like a request is the amount of CPU or the memory that Kuberne uses when deciding like where to like schedule a call. 
 27:56: So a limit is the maximum resource usage. 
 27:59: Allowed for the container for that container. 
 28:03: So, suppose like if I'm deploying a Python microservice on the AWC case, right? 
 28:09: So what I do like I set, I set a CPU request of like, I can set 250 millio and a CPU limit of like 500 millior. 
 28:21: Then the Tubbernets uses the 250 milliose request to like help choose a like suitable mode. 
 28:28: And the container that can use up to like 500 milliores. 
 28:32: So the like main difference was like that, that request help with scheduling and like resource reservation where limit controls resource consumption, and I set them based on the actual workload behavior and monitoring tools. 
 28:48: So the like application like has enough resources without like wasting cluster capacity. 
 28:54: So yeah. 
 29:01: Do you know about the HL7 F HIL exone EDI? 
 29:07: Like Chelsea BI OK. 
 29:08: So, like, What I say like I At LCI. 
 29:20: could you please come again? 
 29:21: Like that was all in one H F H I F H I R. 
 29:29: What is the difference between both of them? 
 29:31: OK. 
 29:32: OK, so the main difference between the, see, basically FSR like is what I can say. 
 29:42: I'll question. 
 29:44: Let me go. 
 29:46: Let me think a bit about it, like, I couldn't recall this. 
 29:53: FSCR, FSL. 
 29:56: Like, I'm not able to recall that. 
 30:00: OK, no, no, you can't go ahead. 
 30:05: Have you worked? 
 30:07: Yeah, I have worked on. 
 30:11: Can you share your skin or open the vis should be code write the data bomb skip. 
 30:16: Create a virtual network or be networking. 
 30:22: By using the telephone, by, by using the telephone, right? 
 30:27: OK. 
 30:28: Yeah, like, I can, let me do that. 
 30:32: OK. 
 30:33: My screen is shared already, right? 
 30:35: Or do I need to share it again? 
 30:38: No, it, it does not share. 
 30:40: OK, let me share it. 
 30:50: Yeah, can you see it now? 
 30:53: Yeah. 
 30:54: Excuse me You can make it. 
 31:02: yeah, that that would be great. 
 31:11: But this is this is not growing one. 
 31:15: like, what? 
 31:21: Do I have to write here? 
 31:23: Yeah, yeah, so. 
 31:49: You. 
 32:28: Yeah. 
 32:44: Yeah, like, I'm configuring the AWS, right? 
 33:01: Yeah OK Yeah Yeah, like, I have written the script of terraform, yeah. 
 34:28: Like, first, I have configured the aid of this provider that specified the reason each one. 
 34:35: Then next, like, I have to find the AWS VPC resource with a CIDR block. 
0:00: 16 And then the text, like for resource identification actually. 
 0:05: Then like I have to find an output block to like capture the VPC ID which we can use like when creating the subnets and like other networking resource. 
 0:16: And like yeah this this is all like what I have like and like we have to run some branch to like execute this but it's the Python so I don't think like it will execute you. 
 0:33: Have you worked on the red hat open shift? 
 0:35: Yeah, red, red hat and open shift. 
 0:37: I have worked on that also. 
 0:39: Can you explain your hands on experience with red. 
 0:43: OK. 
 0:44: So, like, see, basically, my hands some experience with the red hat and like, Open shift like First, like, I package like Python microservice into a Docker container and deploy it on the open site, right? 
 0:58: And like using the deployment configuration services, and then I route to route them to like expose the application internally or like externally as required. 
 1:09: And like I work, I work with the config maps for like application configuration and also for the secret or like sensitive values. 
 1:18: That makes sure like credentials are like not hardcoded in the application itself. 
 1:24: I also like configure readiness and like lives props, so like OpenShift, like can determine whether the application is ready to receive the traffic and whether like a container needs to be restarted or not. 
 1:39: And like from an operational perspective, like I look at the port status, the application logs, the events, resource utilization, and also the deployment rollout status, like when troubleshooting issues. 
 1:54: So, yeah. 
 1:57: OK, how, how do you deploy the application to Grand A? 
 2:00: How do I deploy the application to the Red Hat? 
 2:02: How do you deploy the project to the Red Hat OpenS? 
 2:06: OK, yeah, got it. 
 2:08: So basically I'll deploy my project like with the, I deploy Python microservices to like Red Hat OpenShift using the container images and OpenShift deployment resources. 
 2:19: First, what I do like I package the Python application into a Docker image using a Docker file, right? 
 2:25: Then I build and test the image locally, then I push it to a container registry and log in to the OpenShift cluster using the, the CLI. 
 2:36: And once it is connected, I select the appropriate project or like name space, and then I configure the like required involvement variables, the END and secrets and config maps. 
 2:50: then what I do, like, then like, I deploy the container image using a deployment, expose it internally through a service, and, configure like route if the application needs like external access. 
 3:03: And after the deployment, like I verify the port status. 
 3:07: I also check the application like logs to confirm that the like readiness and the liveness probes are like working correctly. 
 3:15: And like if something fails in between, I use like some commands like what I can say like get pod status, describe the pod like these commands I use to like troubleshoot the issue. 
 3:28: So yeah, this will be my approach for like deploying a project on the open secure. 
 3:35: OK, so how do, how do you scale the. 
 3:39: How do I scale the application in OpenShift? 
 3:41: OK. 
 3:42: So, for scaling the application in OpenShift, like what I do is like, it depends on the workload, I can say. 
 3:49: Like, we can scale applications either like manually or automatically using the horizontal auto scaling, right? 
 3:56: So, first, I check the existing ports and the deployment using the OC gate ports and OC gate deployment. 
 4:05: So, for like, For manual, how do you scale? 
 4:11: How do I, how do I scale? 
 4:13: So like for manual scaling, like I can use OC scale deployment like and I can use the replicas equal to 5 or 10, as I said, like this increase the application to like 5 pod replicas or 10 pod replicas for automatic scale, like I can configure and like HPA based on the CPU utilization or the memory matrix. 
 4:38: So, like, when and like average CPU utilization exceeds the target of 70%, OpenShift can like automatically increase the like replicas based on the demand. 
 4:49: So when traffic decreases, like it can scale down gradually. 
 4:54: So yeah, I'll also like configure a readiness probe like resource request and also limit to like make sure like traffic goes only to the healthy part. 
 5:04: How, how do you monitor and open for mon monitoring and opens it like what I do, like, see for monitoring, like I monitor the application health port status, resource utilization and deployment performance. 
 5:18: I use some commands like OC get pods to like check whether the pods are running. 
 5:24: And OC logs to like investigate like application errors, and OC describe or to like check events such as like failed scheduling, the image pool errors, or like containers restart. 
 5:38: like I also use, like, I also use the OC top parts like to check CPU and memory utilization. 
 5:47: OK, other than, how do you ensure high ability for workloads? 
 5:52: How do I ensure high availability? 
 5:55: like, for, like, see, for the high availability, I ensure like in open site like by running multiple replicas of the application and like distributing traffic across the healthy parts using a service, right? 
 6:09: So, suppose like if my application If my Python microservice application runs with 3 replicas, right? 
 6:16: And 1 pod cluster, like pod crashes in between. 
 6:20: So, the other 2 can like continue handling request while OpenShift like works to replace the frail pod. 
 6:28: And I configure, like I configure readiness and lightness prop, so like unhealthy containers like can be detected and traffic is like directed only to the ready pods. 
 6:40: And one thing I also use is like the what I say, the anti-affinity or like topology spread constraint to distribute replicas across different nodes that reduce the risk of single node failure affecting the entire application. 
 6:57: And for changing the traffic, like, I configure auto scaling and appropriate like resource request and limits. 
 7:04: So, yeah. 
 7:09: Yeah, I think I'm done from my side. 
 7:11: Do you have any questions, or I will get back to you? 
 7:14: like, I don't have any, like, I'll just, I want to know like what will be the interview process. 
 7:23: might be best to you. 
 7:23: OK, that, that's OK. 
 7:28: Thanks for your time, Sanjay. 
 7:29: Have a nice day. 
 7:35: I I 91. 
 7:42: Is that better? 
