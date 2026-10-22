0:00: OK, how are you? 
 0:02: Oh, I'm, I'm fine. 
 0:03: I'm fine. 
 0:04: I, I can't, read your name. 
 0:05: May I know your name? 
 0:08: OK, OK, I will introduce myself, so give me one second. 
 0:11: Sure, I'm taking the instructions, then you can, start. 
 0:15: Sure, yeah, very good. 
 0:20: So I'm checking any screen sharing was there or not. 
 0:25: Sure. 
 0:26: OK, OK, there is no screen sharing. 
 0:29: That's fine. 
 0:30: OK, so I will introduce myself. 
 0:31: So my name is Subani. 
 0:33: I'm taking your interview on behalf of Sonata Software. 
 0:37: can you please introduce yourselves, your project experience, rules and responsibities and technology that. 
 0:44: Sure. 
 0:45: So, hi Sowani. 
 0:47: my name is David Kumar, and I'm, I'm, almost, 10 years of experience as in software engineing mainly focused on Python backing and development, and like, full stack application development. 
 1:00: Like, currently I'm working as a lead Python developer and, Cumberland Pharmaceuticals, like, In my recent role, I'm responsible for developing and maintaining like Python-based applications like, you know, building the APIs and, implementing business logics and integrating lot like databases and improving the application performance and on the security sides also. 
 1:23: So these are the major works I have done, I'm, I'm doing in my current, role, like from a technology perspective, like my primary expertise is in Python, Django. 
 1:35: flask, like fast API and for the, these are the four major for the backend development. 
 1:42: I also work for the like work on the like SQL and relation databases for handling like complex queries, across like multiple tables on like, like on the front side I have worked with HTML CSS, JavaScript, Yact, apart from like these are the major tech, Friends and technologies, I would say, I'm working on also like I have worked on a few, you know, few times like on the angular side like apart from that like I have experience with the AWS and other cloud technologies like. 
 2:16: , like, Docker, Cinities, CSCD pipelines, and like automated testing, and, like these are the like relational databases, SQL, I already said like on the non-relationary databases I have, a bit having the experience so on, on different projects up to, up to. 
 2:38: In my career up to now, and, so majorly like I have, like in my responsibility like I have very like when I'm all over the, development side thing and apart from development like, I, I participate in court reviews, technical discussions, agile plannings and like requirement. 
 2:59: Analysis like I collaborate colleague like closely with like engineering managers and product managers and like other developers, you know, to to get the requirements and like business requirements with, you know, long term scalability maintainability. 
 3:17: So these are the major, work I have done and yeah. 
 3:22: OK, fine. 
 3:23: Are you having any disturbance with the fans on that something in my end? 
 3:27: No, no, your, from your end it's very clear and your voice is pretty clear. 
 3:31: I hope, you are, I mean, having the same experience from my side also. 
 3:37: Yeah, yeah. 
 3:37: OK, fine. 
 3:39: so can you please explain about your, current project? 
 3:42: Yeah, oh yeah, of course, like if I talk about my current project, then, like I'm, I'm working as a lead Python, developer here. 
 3:50: So my main objective of the project is to, you know, bring the, business information from the multi, like, internal systems into a centralized application so you can, you know, access the relevant records and like retrieve information. 
 4:07: And like, you know, manage, manage their workflows from efficient, like, like more efficiently. 
 4:14: So on the technical side, if I talk like, Python, Django, first API like depend on, depends on the requirements because we have different, modules based on these, different, services, we have used the frameworks accordingly and even the rest APIs like actors or communication layer. 
 4:35: for fronting, like, as I already said, the technologies we have used and, and, like, like, for example, I, I can give you the use case, in, in my, like, when I, like, there is a use case, of our project, like when a user searches for a particular business record, the fronting sends a request to the backend API and like, and the API validates the request, applies the required business rules and requires the relational databases like using SQL. 
 5:08: And we would drive out the relevant information from like multiple related peoples and like process it and returns, you know, a decent response to the front end. 
 5:21: So we also handle like scenarios like, such as invalid inputs, missing records, database records, and unauthorized, you know, access. 
 5:32: So these are the major things and major parts, as I say, like, like, reviewing the database indexes, like works on the SQL queries. 
 5:42: So these are the major work, I have pretty much done on. 
 5:48: OK, fine. 
 5:49: So can start, suppose you were full stack fee is, integrating a third party payment gateway into an existing application with hydrofic. 
 6:00: So the vendor, the vendor CP is unreliable and has intermediate outages. 
 6:06: So how would you architect the integration to ensure a seamless user experience and maintain transactional integrity. 
 6:16: OK, so for, for that case, like, if I have to like maintain seamless user experience and like maintain a transaction integrity, so for that first I would like to keep the payment gateway integration in a, in a separate, the payment, service layer in like in my, project, and like, in the back end like rather than, you know, calling the vendors API like directly from the front end or like, you know, mixing like payment. 
 6:43: Logic with the with the core of business logic. 
 6:46: So, first of all, like, this, this makes the, you know, integration easier to maintain like, and test and and replace if if change, change if we need to change the the payment provider in the future. 
 7:01: So like that and, for example, like, if, like when I use it clicks the pay button or, like, fronting calls are like Pythonri API like build, build with like a fast API or Django or any other framework. 
 7:16: So, so the backing like backing creates a payment report in our database with a unique transaction ID and like. 
 7:23: Initial status such as pending or like or or whatever we we we want to put on and like then it initiates the payment for with the with the third party gateway so the most important thing here like I would say like there is like item potency where I would generate a unique item potency key for like each payment attempt and like pass it to the, you know, vendor if the gateway supports it. 
 7:49: this prevents like duplicate charges and you know, when the user clicks the pay button multiple times, sometimes it happens very generally and you know back in retries are like request after a timeout. 
 8:01: So these are the major things. 
 8:03: And second, like I can implement like timeouts, limited retries, and a circuit breaker in that, and, for like, transient network failures or like, you know, we can retry the request and increasing delays. 
 8:18: and like, other than that, like I can pro, I, I would use like, web books or like, you know, asynchronous processing so that whether the gateway supports them. 
 8:27: So wherever like the gateway supports them and gateway can, you know, notify our back in when a payment succeeds or fails or like, you know, changes the status in, point of time, yeah, so these are the major things I would do, in this particular case. 
 8:43: OK, fine. 
 8:44: Suppose a sudden spike in user traffic causes your full stack apps batted to fit the resource limits and the frontend to startup. 
 8:55: So can you walk through how do you diagnose, prioritize, and address both immediate and long-term scalable issues while ensuring minimal user disruption. 
 9:06: Of course, like, of course, if I, if I want to keep the minimal user disruption in this case, so I would first like focus on like diagnosis. 
 9:15: I would like check our monitoring, dashboards or like, application logs or like cloud matrix to identify where, where the bottlenecks is occurring first of all. 
 9:26: So one like for front end, I would like check browser, network request, JavaScript errors or like API latency. 
 9:35: So like whether the application is making too many simultaneous you know simultaneous requests or like repeated repeated fetching the same data and and other than that like The, the immediate migration, like, I would use like, for immediate migration I would use like, the first identi like I would first identify the most crucial user journeys, you know, and like, I would say like prioritize those first of all. 
 10:08: And if, if like, if, if, we are, we are running, on AWS I would like check whether our, application instances or like containers are, you know, like reaching their, resources limits at least. 
 10:23: And depends on the architecture of the scale of the backing, and like backing using, additional instances or containers so that like, you know, increase the available resources if necessary and, consider appropriate water scaling policies, if needed. 
 10:41: And At, at that time, like, at the same time, like I would, you know, protect the back end, from the overload by like implementing rate limiting or like request time amount or like, bo boundary concurrency so, so that, we, we are not having any outrages or, or any, any of the cash issues, from, from, from the, you know, the user side or, resources side and for the front end like I would improve their, I would improve the user's experience like by avoiding like unnecessary calls, API calls, I would say, and, and like Implementing like paging nation for large users using the bouncing for, you know, search imports and caching data, like doesn't which, which, that doesn't change frequently. 
 11:34: So these are the major things I would do and for like Long term, solution, I would load test the application very, very much needed. 
 11:44: We, we need to like maintain the application long term to understand like its capacity and like, you know, identify the maximum, sustainable traffic. 
 11:53: So yeah, these are the major things I would, do and try to diagnose and So yeah, suppose, you are leading a full stack team launching a new product in 3 months. 
 12:08: So by the way, a core business requirement changes, so impacting both EPA contracts and UA workforce. 
 12:16: OK. 
 12:16: So how do you adapt the architecture, coordinate across front end and back end and ensure delivery scale contact. 
 12:25: Mhm. 
 12:26: Yeah, so, like, for keeping this delivery, like, stay on track, like, first, like first step I would, I would take like, I would arrange a discussion with the first of all, like, product manager or like engineer engineering manager, like proper key, key stakeholders to, you know, clarify the new. 
 12:46: One first of all, because, like why it's changing and, what, what the expected outcome, is there, is there going to be and like, then, then I would like work, you know, which I think to perform an impact analysis covering the API contracts for like. 
 13:07: Like back in business logic or like databases schema or like Printing components and like existing workflows I would talk about and on the back end I would review the existing API contract and like identify the changes needed and and request and response to schemas or like I would Update the API specifications, validation rule, business rule logics, and if on the front side I would like, I would, coordinate like closely with the react team or, or any other team wherever that present, in, in, in, in that scenario like to make sure like everyone understands the updated API contract and like. 
 13:50: Other than, like we, we, we, we would agree on that request parameter or like a response structure and the responses, loading state before like implementing and like implementing like implementing the changes and like, from a delivery perspective I would like break the, I would break the, you know, requirements, into a smaller task estimate that forward or like. 
 14:16: Prioritize them like based on the business value and like technic technical dependencies. 
 14:21: So I would like also make sure you know we we have automated unit tests and like API integration test and and doing test like covering the affected workflows and you know for for like deployments. 
 14:34: So since I'm being in the team, so I would keep the communication consistent through the regular standard. 
 14:41: Technical discussions like the regular, discussions, very much needed and progress reviews and on, on each and every site. 
 14:50: So yeah, that's, my approach to understand the change and assess assess the impact like keep the API like, contact, contract clear and, coordinate funding that can development and family. 
 15:03: So yeah, that's. 
 15:05: OK, OK, fine. 
 15:07: Suppose you need to compare and contrast the component life cycle models of Pread, Uaj, and handle. 
 15:15: So focusing on how each framework manages the initializations, updates, and the talk. 
 15:21: So what implication do these differences have for handling the side effects and state synchronization in complex applications? 
 15:33: like, these are the, like, first of all, like, on the, the react view of like, Amber all managers, like, you know, components like cycle, so, If I, like starting with React, like the life cycle is very closely tied, to rendering. 
 15:49: So when a company goes renders, we typically use, use effect to perform the side effects such as like patching data from a, SP Python STPI or setting up subscriptions, registering the, you know, registering all, all even event listeners when, when the dependencies often effect change like reactors, the cleanup, from the previous like effect before, running it again. 
 16:17: So when the component is removed, the, the cleanup function runs to, you know, release resources. 
 16:23: So, And in, in the view is like provides a more like explicitly defined set of life cycle, I would say life cycle hooks like during initialization hooks such as on before mount or on mounted, like let's, let us perform like setup work and and like during updates like view, view, views like Reactivity systems, you know, tracks dependencies and like updates the relevant parts of the UIA when, when, when reactive state changes like, so these are the, I mean, I mean, major, things happen on the real side and, Amber side, like if I talk about like Amber has a more, convention-driven component model. 
 17:09: So, in like, in like, model number, if we talk like component closely, you know, use, life cycle-related modifiers such as did insert or like will destroy, like when, when dot like. 
 17:23: Related setup and cleanup are required. 
 17:26: Amber also, you know, provides the, track, tracked the state like actions, state actions, or it's broader, application architecture from like managing data flow. 
 17:37: So for, for asynchronous operations and like external resources, I would use appropriate cleanup mechanism like including destruct destructors or like modifiers. 
 17:48: rather than, you know, like relying on the arbitrary, life cycle callbacks. 
 17:54: So these are the biggest difference in the react, like emphasize, you know, rendering the rendering and effects like, yeah, we, we combines, you know, life cycle hooks with a, reactive dependency system and Amber provides a more convention-driven, structure for component behavior. 
 18:12: OK, so can you explain the role of keys in list rendering for React, Ua JS, and Amber? 
 18:21: Why are keys important and how does each framework utilize them and what are the critical consequences of improper key usage for rendering the performance and state consistency? 
 18:34: Of course. 
 18:35: So, yeah, like, first of all, I would say like, like in, in react and we like keep, keep plays an important role when, when, when the rendering list of data dynamically. 
 18:47: So the main purpose, like this first of all, like, improves the, rendering efficiency and like, you know, prevents UI state from getting associated with the wrong item. 
 19:00: So, in, in react like we use, key prop, when, when rendering, list, like I, ide ideally like, I use a unique and stable identifier from the database such as like record ID or rather than like using the, you know, array index or something like that. 
 19:19: So that's what I would do in react and like, view view GS like follows a, a similar concept, we use the, key attribute on. 
 19:28: You know, derivatives like V for for like we use uses the key to, you know, track the identi identity to, you know, each, each random element or component. 
 19:42: So like without, without a stable key like, you, you may, you know, in like, reuse the existing dom element in in way like. 
 19:54: in ways like that are not appropriate when list items contain local state or, or foreign goods. 
 20:01: So I would use something like. 
 20:04: like product ID rather than, you know, rather than the array index, so in Amber like handle Amber handles like a rendering through it, like templates like commonly using, each helper, and like, we can specify like stable, stable identify using the key option and so, so, so, Number can track items like correctly when the collection changes and like biggest problem like with improper key like keys or you know occurs when we we we use indexes or like list that can change I suppose use it second record in our less than, you know, another, another record is inserted in at the beginning. 
 20:48: So, so if indexes are, you know, used as the keys, so the framework may reuse the existing component instances for different records. 
 20:56: So, so, in terms of like performance, I would, unstable keys can, you know, can cause unnecessary component updates or like remounting or which, which waste the resources like, from a state, consistency perspective, and they, they can cause incorrect UI behavior and, confusing the user experience very well. 
 21:16: So that, that's what I mean, I would say, accordingly using of the keys. 
 21:24: OK, fine. 
 21:26: suppose aAS platform, likely badger which aggregates, user activity data using complex SQL queries. 
 21:37: It is now exceeding its maintenance window and affecting morning operations. 
 21:44: So how would you approach for diagnosing and resolving this problem to restore the performance considering data volume growth and for design. 
 21:54: OK. 
 21:56: Considering like data volume growth and like the query design, so I would say like, first I would first of all like com compare the current job execution time and it's like historical performance, I would say to understand when the slowdown started first of all. 
 22:13: And I would like to check whether the issue is like caused by increasing data volume or like changing query execution plan or like database resource connection or like or inefficient joints or aggregations is the is the real reason. 
 22:29: So that's what I would first of all like know the real reason. 
 22:33: And since the job uses like complex, field queries and, like, I, I, I would start by analyzing the distribution plan and like identifying expensive operations like full table scan or like these are the major expensive operations like large sorts or like repetitive joints or Like, you know, there are aggregatory aggregations over like your unnecessary rules. 
 22:58: So I would also review query execution times like that, databases, database like CPU and memory utilization, desk IO. 
 23:08: I would check and so these are the, in, in, in, in this case, I would check and I would first look at filtering the data as early as possible and selecting only like the required columns and optimizing viewing conditions. 
 23:22: I would review indexes on like you know, frequently filtered and, you know, the joint columns. 
 23:30: Where, like, while considering their impact, to, to on, on like right performances. 
 23:36: And my next focus would be like reducing the amount of data we process like repeatedly. 
 23:41: So, instead of, you know, reca recalculating all historical aggregates every, every night, so I would consider incremental processing, and like We could, we could use a watermark such as like last successfully processed even time stamp to, you know, identify new or change required and updates the, only the affected aggregates. 
 24:06: So if, if the aggregation is still expensive, I would consider pre-aggregated tables or materialized views or like, depending on the data, database, and the freshness requirement. 
 24:19: So yeah, these are the major things I would try to do and fix the issues if, if the volume and the, you know, quality, volume and the quality design is the issue, so yeah. 
 24:32: OK, fine. 
 24:33: Suppose, your company's website is experiencing this slow performance during the traffic spikes, so you are using AWS, but timber architecture would apply as you RTC. 
 24:48: So how would you identify the bottleneck and recommended implements using the native cloud tools and services. 
 24:55: OK, so, yeah, in this case, like, first of all, if, if I am going to like, I would first like identify whether the bottleneck is coming from the front end or like application servers or like databases or any, any external services. 
 25:12: So that's what I would try to first diagnose it. 
 25:14: I would like to start with the, like, Amazon for AWS like Amazon Cloudwatch to review the CPO television memory uses, where like applicable, Through the, you know, appropriate agent or container matrix, network traffic. 
 25:30: request counts, error rates. 
 25:32: So these are the, I would, I would like correlate these matrix with, with the, traffic spikes to, to understand exactly where, when the performance like starts degrading. 
 25:43: So yeah, and I would check like application load balancer matrix to, you know, understand request volumes, target response times, and like STTP and animals. 
 25:54: So and like whether they request are, you know, being. 
 25:59: Distributed properly across application instances. 
 26:03: So if, if like, back end is running on easy to I would like a first check-in stance resource utilization and scalable scaling activity. 
 26:13: So, If we are like using ECS or EKS, I will look at at the container CPU and like memory utilization task or like for what help I can, I would check. 
 26:24: So these are the, I would like things I would check and if application CPU like utilization is like you know, normal, but latency, API latency is high. 
 26:35: So I would investigate the database and like, you know, longstream dependencies for for, for, for, for this reason and, for like AWS, like, RDS database or like, I would be, I would use like cloudWatch and Performance Insight for the Available data database inside capabilities to identify like slow lo queries and connection saturation. 
 27:01: So these are the major things and on the front end side I, I would check like browser, developer tools and where appropriate, wherever needed and, Amazon Cloudfront to, you know, improve the static asset delivery. 
 27:13: First of all, we can check that on the front side. 
 27:16: So yeah, if you stop. 
 27:18: bottle neck is once the water leak is clear, so I would like to implement the appropriate fix for that, rather than like, you know, scaling everything incrementally and, you know, so yeah, unnecessarily I would, I won't do anything and I would configure, auto scaling policies, caching database optimization, appropriate timeouts, concurrency limits. 
 27:40: So yeah, these are the major, things. 
 27:44: I suppose, your company stores the sensitive customer data in Google Cloud storage. 
 27:50: So a recent audit revealed some buckets are publicly accessible. 
 27:56: So as a lead plumber engineer, how do you address this issue and prevent it from reoccurring across AWS Azure and GCP environments? 
 28:05: OK. 
 28:06: Yeah, so for the, for this case, exactly like, like, first I would, like identify all public publicly accessible buckets like in GCP, using like, cloud console, cloud audit, audit logs or like security command center. 
 28:22: So I would, I would determine which, which bucket contains like sensitive customer information. 
 28:28: Whether like public whether public access was intentional or like whether there is any evidence of, of unauthorized access is there. 
 28:38: So for measure like remediation, I would I would remove unfiltered public information from the affected buckets and objects. 
 28:50: So I would enable like public access prevention, enforce like uniform bucket level access, whenever, wherever appropriate. 
 28:59: And I would like to use also like review IM policies to identify only permissive rules such as granting. 
 29:09: Access to, you know, all users or all authenticated users and replace them with least privileged access for like appropriate users and service accounts. 
 29:19: And at the same time, like I would coordinate with our security and compliance teams to assess the exposure period, logs, and next I would like investigate the root cause, And like if if a developer made made a bucket public like troubleshooting an application, something like that, so I would try to, first of all, find the root cause in that and for long-term prevention, I would like implement preventive guardrails and continuous monitoring across like AWSSO or ATCP and I would use a, S3 block public access for AS, so these are the major things that are on the azure site. 
 30:01: I would disable anonymous blog access at the storage account level. 
 30:06: So these are the major things I would take on. 
 30:08: We can. 
 30:11: OK, fine. 
 30:12: So I will give one coding question. 
 30:14: So, and I will be content and I have in your screen. 
 30:19: So give me a second. 
 30:20: It will appear two tabs in your screen and it's 
0:00: , so are you able to see now and then and that, yeah, I'm able to see the content done, And coordinated that as well, right? 
 0:14: Yeah, now I can see that. 
 0:16: Yeah. 
 0:17: OK, OK, fine. 
 0:18: The content are in your question and you need to write the logic only for a later time. 
 0:32: So I need to implement the thread-safe Hilarri cache class in Python. 
 0:38: So we should support Git and foot operations. 
 0:48: This you can write the logic, You can select the language as Python from this drop off. 
 2:57: Yeah, so honey, I think, this is the logic, according to me. 
 3:02: So do I need to run or I can't see any button. 
 3:05: No, it's not required. 
 3:07: Option one here. 
 3:09: Yeah, that's fine. 
 3:10: OK, OK, fine, Anil Kumar, so I have done this interview. 
 3:15: I will share the feedback to my family, and then we'll get back to you. 
 3:20: Sure, sure. 
 3:21: can I have a, yeah, can I have a small question? 
 3:25: yeah, I, I, I mean, I just want to know about a bit about the role and, you know, so we will let you know, so we have a few more rounds to be there, yeah, initial, right, so we'll let you know the brief detail on the road and the response of the rounds, yeah, that clear here we clear here we can get it, Few more clarity on the roads and whatever role on the project. 
 3:53: Sure, sure may I know about the interview rounds and, and processes yeah. 
 4:00: Yeah, so, basically it will be one more round to be there. 
 4:03: So it depends on the performance on you. 
 4:08: It depends. 
 4:10: It will be 1 room or 2 rooms. 
 4:13: 2 depends on the next room. 
 4:15: Yeah, sure, yeah, OK, OK, fine. 
 4:20: OK, thank you, thank you so much. 
 4:21: Thank you so much. 
 4:22: Have a nice day. 
 4:23: Bye-bye. 
 4:24: OK, bye bye. 
 4:25: Thank you. 
