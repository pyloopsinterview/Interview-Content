Interview Transcript – Aditya Sreeramoju
 
1. Interviewer: Introduce yourself.
 
Aditya:
Hi, my name is Aditya. I have around 10 years of experience in backend development, primarily with Python, FastAPI, REST APIs, microservices, AWS, Kubernetes, and SQL databases.
 
Currently, I’m working as a Lead Python AI/ML Developer on the Ascension healthcare project, where I develop backend services, integrate APIs with databases and AI/ML workflows, and handle production troubleshooting and performance optimization.
 
I also have experience with Node, Microsoft Access, and AI-assisted development using tools like Claude. My main strength is building reliable, scalable backend services and solving real-world production issues.
 
 
---
 
2. Interviewer: Tell me about your daily activities as an experienced working professional.
 
Aditya:
On a typical day, I start by checking the current sprint tasks, production issues, and priorities from the team. Then I usually work on Python backend development, mainly using FastAPI to build or enhance REST APIs and microservices.
 
In my Ascension project, for example, I work on APIs that receive healthcare-related information, validate the request, apply business logic, interact with databases or downstream services, and return the required response.
 
I also spend time writing SQL queries and checking database performance when an API is slower than expected.
 
Another important part of my day is production support and troubleshooting. If there’s an issue, I check application logs, Kubernetes pod logs, service communication, database queries, and AWS configurations to identify the root cause.
 
I also participate in code reviews, unit testing, debugging, and technical discussions with the team.
 
I use Claude and other AI-assisted development tools to understand existing code, generate test scenarios, identify potential issues, and speed up development, but I always review the output before using it.
 
So overall, my day is a combination of development, troubleshooting, testing, code reviews, database work, and production support.
 
 
---
 
3. Interviewer: Give me a brief introduction.
 
Aditya:
Hi, my name is Aditya. I have around 10 years of experience in backend development, primarily with Python, FastAPI, REST APIs, microservices, AWS, Kubernetes, and SQL databases.
 
Currently, I’m working as a Lead Python AI/ML Developer on the Ascension healthcare project, where I develop backend services, integrate APIs with databases and AI/ML workflows, and handle production troubleshooting and performance optimization.
 
I also have experience with Node, Microsoft Access, and AI-assisted development using tools like Claude. My main strength is building reliable, scalable backend services and solving real-world production issues.
 
 
---
 
4. Interviewer: Tell me a little about your recent project and what exactly you guys are doing on the technical side, not on the business side.
 
Aditya:
Sure. In my recent project with Ascension, I’m mainly working on the backend and AI/ML integration side.
 
Technically, we have Python-based backend services built using FastAPI. We expose REST APIs that receive requests, validate the incoming data, apply business logic, and communicate with databases and other internal services.
 
We’ve separated different functionalities into microservices so that each service can be developed, deployed, and scaled independently.
 
On the infrastructure side, our services are containerized and deployed on Kubernetes in an AWS environment. I work with things like pod and application logs, configuration, service-to-service communication, deployments, and troubleshooting issues in different environments.
 
I also work quite a bit with SQL and database integration. If we see an API becoming slow, for example, I look at the application logs, database queries, and downstream dependencies to identify where the bottleneck is and then optimize the code or database interaction.
 
On the AI/ML side, I support the backend workflows that provide data to downstream AI/ML components.
 
So overall, my role is a combination of Python backend development, FastAPI, microservices, databases, AWS, Kubernetes, and supporting AI/ML workflows.
 
 
---
 
5. Interviewer: Suppose in Kubernetes, I have created my pods and everything is good. Deployment is also going fine, but occasionally some pods are dying. It is not continuously happening. How would you debug that issue?
 
Aditya:
Yeah, if the pod is dying occasionally and not continuously, I would treat it as an intermittent issue and first try to find out why Kubernetes is restarting the container.
 
I would start with kubectl describe pod and check the Events, container state, last state, restart count, and exit code.
 
The exit code and reason can immediately tell me whether it was an application crash, OOM kill, probe failure, or something related to the node.
 
Then I would check the logs, including the previous container logs, because if the container has already restarted, the current logs may not contain the failure. I would use kubectl logs --previous and correlate the timestamp with the Kubernetes events.
 
If I see something like OOMKilled, I would check the pod's memory requests and limits and also look for memory spikes or a possible memory leak in the Python application.
 
If it is a liveness or readiness probe failure, I would check the probe configuration and whether the application is becoming temporarily slow or unavailable.
 
I would also check the node-level information, because sometimes the issue isn't inside the application. I would look at node health, resource pressure, CPU and memory utilization, and whether Kubernetes is evicting pods.
 
For an intermittent issue, I would also correlate the timing with traffic spikes, database connectivity, downstream service failures, or deployment and configuration changes.
 
So my approach would be: first identify the exact restart reason, then correlate logs and Kubernetes events, check application and resource behavior, and finally reproduce or monitor the condition if necessary.
 
I wouldn't just restart the pod and consider it fixed. I'd try to identify the root cause.
 
 
---
 
6. Interviewer: Suppose in AWS I have one Lambda function. It is supposed to execute at 5 AM, but occasionally I see it executing at 5:10, 5:20, or 5:30. How can I fix it, identify the issue, and what is the process?
 
Aditya:
Yeah, if a Lambda is supposed to run at 5 AM but occasionally starts at 5:10 or 5:20, I would first check whether it is actually a scheduling issue or an execution or concurrency issue.
 
I would start with EventBridge or CloudWatch, depending on how the Lambda is triggered. I’d verify the schedule expression, the configured time zone, and the actual invocation timestamps in CloudWatch Logs and Lambda metrics.
 
Then I’d check the Lambda Duration, Throttles, ConcurrentExecutions, Errors, and Invocations metrics.
 
If there is throttling because the account or function has reached its concurrency limit, I would investigate that as a possible reason for the delay.
 
I’d also check whether the Lambda is being triggered through something like SQS, EventBridge, or another asynchronous source, because in those cases there can be a difference between when the event is scheduled and when the Lambda actually starts processing.
 
For example, if it’s an EventBridge scheduled Lambda, I would check the EventBridge execution history and compare that timestamp with the Lambda START timestamp.
 
That tells me whether the delay happened before the Lambda was invoked or after the event reached Lambda.
 
So my debugging process would be: verify the trigger, compare the scheduled time versus actual invocation time, check CloudWatch metrics and logs, check throttling and concurrency and retries, identify the source of the delay, and then fix that specific bottleneck.
 
 
---
 
7. Interviewer: The schedule expression is already good because it works most of the time. Occasionally we're getting 5:10 or 5:20. So we need to check the schedule expression, right?
 
Aditya:
Yeah, exactly. If it runs at 5 AM most of the time and only occasionally starts at 5:10 or 5:20, I wouldn't immediately assume the schedule expression is wrong.
 
I would still verify the schedule configuration first just to rule it out, but then I would focus more on what happens around the invocation.
 
I’d check the EventBridge invocation history, CloudWatch metrics, Lambda throttling and concurrency, and the Lambda logs.
 
The key thing I want to determine is whether EventBridge triggered the Lambda late, or whether the Lambda was triggered at 5 AM but actually started processing later.
 
Once I know that, I can narrow down the root cause much faster.
 
 
---
 
8. Interviewer: Can you share your screen once, please?
 
Aditya:
Yeah, sure. Let me share my screen.
 
 
---
 
9. Interviewer: Is it visible to you?
 
Aditya:
Yeah.
 
 
---
 
10. Interviewer: Any online Python IDE of your choice, please.
 
Aditya:
Sure.
 
 
---
 
11. Interviewer: The second one could be better. The first one is very slow.
 
Aditya:
Yeah, let's go for the second one.
 
 
---
 
12. Interviewer: I'm typing something in the chat. Please don't read it out. Whatever you understand is completely fine.
 
Aditya:
Sure, I understand.
 
 
---
 
13. Coding Question
 
Interviewer asked:
Print all the repeated values and how many times they are repeated. If a value is not repeated, don't display it.
 
Given list:
 
myList = [1,2,3,4,5,6,7,8,9,0,1,2,3,4,5,6,1,2,3,4,5,6,7,8]
 
Aditya's approach:
 
myList = [1,2,3,4,5,6,7,8,9,0,1,2,3,4,5,6,1,2,3,4,5,6,7,8]
 
count = {}
 
for value in myList:
    count[value] = count.get(value, 0) + 1
 
for value, frequency in count.items():
    if frequency > 1:
        print(value, frequency)
 
Explanation to interviewer:
 
I’m using a dictionary to maintain the frequency of each value.
 
First, I iterate through the list and increment the count for every value. Then I iterate through the dictionary and print only the values where the frequency is greater than one.
 
So values that occur only once are not displayed.
 
 
---
 
Short version to send as interview notes
 
Interviewer topics covered:
 
Self introduction
 
Daily activities
 
Recent project and technical responsibilities
 
Python/FastAPI backend development
 
Microservices
 
AWS and Kubernetes
 
Kubernetes intermittent pod failures and troubleshooting
 
AWS Lambda scheduling and troubleshooting
 
EventBridge/CloudWatch
 
Lambda throttling and concurrency
 
Screen sharing
 
Python coding problem: finding repeated values and their frequencies
 
 
Technical areas demonstrated:
 
Python, FastAPI, REST APIs, microservices, AWS, Kubernetes, CloudWatch, EventBridge, Lambda, SQL/database integration, production troubleshooting, performance optimization, and AI/ML backend integration.
 