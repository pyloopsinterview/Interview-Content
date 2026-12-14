0:00: 2 minutes, but yeah, sorry, I was just setting up the thing so I got late, yeah. 
 0:06: I don't know like. 
 0:08: Yeah, so what, let me go through, summarize what we are looking for. 
 0:13: We're looking for a senior partner engineers. 
 0:16: we are working with a client. 
 0:18: It's an online university. 
 0:20: So what is, we have, we have moving parts of the system. 
 0:26: We are just not, actually migrating a model application to a, even driven architecture, so. 
 0:36: there is a bit of open Alex. 
 0:37: I don't know if you know, know about this term called open Alex. 
 0:40: It's another platform and the sales for the middleware part time we are using. 
 0:50: Yeah, there's bit of angular, like it was used to be but, but now they're using anglers. 
 0:56: Yeah, that is a full textile with what we're looking for, yeah. 
 1:04: I can just do that, yeah, go ahead. 
 1:07: Yeah, like, one moment. 
 1:09: Let me, let me also record this so that, yeah, once it starts recording, you will be and audio will, follow up. 
 1:17: You need to bring me another letting you know. 
 1:20: OK, great. 
 1:31: And Yeah, not good. 
 1:39: Yeah, yeah, should I start with my intro? 
 1:43: Yeah, yeah, you start with your interaction. 
 1:45: Yeah, so like my full name was Amrit Paul Singh Mali, and I have around 13 years of experience in software development primarily focused on Python backend development, full stack applications, microservices. 
 1:59: And also the cloud technologies and recently I worked with like Wisconsin Department of Health Services as a principal Python developer. 
 2:09: we are like we are building a centralized healthcare information management and like a workflow processing platform. 
 2:15: And my main, main responsibility is designing and developing the back end microservices using Python and the fast API, building rest APIs, integrating post SQL databases, and also implementing the asynchronous processing for like, complex business workflows. 
 2:33: And, for example, like, when a departmental user submits a healthcare record our fast GPS service. 
 2:41: validates the information, apply business rules, storage and postcare skills, and, we, we also handle long-run operationals like, additional, validation, sound stream system updates, through, through the background process and to, improve the application responsiveness and, like from a tech. 
 3:01: Technical perspective, I have a strong hands-on experience with the Python API flask, Django on the back end side and like and Mongo DB on the database side and like I also worked with Docker Cubans, AWS, Tera, CICD pipelines, and also automated testing using Fitest. 
 3:22: And apart from that, I also worked on the front end using React and UJS. 
 3:27: So that's pretty much all. 
 3:30: If you don't mind, I don't see your hands. 
 3:32: Could you little bit, far, far from your, yeah, far from your screen, yeah. 
 3:39: So yeah, as you mentioned that you work with APIs, right, yeah, I don't you just, differentiate between restful APIs of your Yeah. 
 3:52: Mhm. 
 3:52: Sure. 
 3:53: So, like the major difference between these two is like, the, the rest APS like we are typically have, multiple endpoints and, like each, each endpoint like represents a specific result for our operations. 
 4:06: For example, in, in the current healthcare project we have like separate fast AP endpoints, like to create the healthcare records, the drive records, also like to You can say update information on task like processing status like we use STTP methods like date post port and delete along with the appropriate status code and the request validations and with graphQL the the approach is like different like instead of calling multiple endpoints, clients generally interact with a single graphQL endpoints and request like exactly the fields they need. 
 4:45: And this is useful when front-end application need data from multiple resources like without making several API calls. 
 4:55: Do you know about this film called DSM? 
 4:59: the, talking about in, the back end for printing. 
 5:05: Yeah, yeah, like, yeah, yeah, absolutely, yeah, like it's an architectural pattern like, when we create a dedicated backend layer for particular front-end applications. 
 5:20: rather than having every front and communicate directly with the multiple back and microservices. 
 5:25: For example, like in, in my current project, like Imagine, Imagine like we have a departmental dashboard. 
 5:34: That needs, healthcare record details, processing status, and the department, information. 
 5:41: So without, without a BFF, the front end might need to call 3 or 4 different banking services independently, but With a BFF layer, the front-end makes one request to the BFF and the BFF communicates with the required back end services, aggregates the response, applies any front-end specific logic and returns a consolidated response. 
 6:07: OK, OK, so do you have any experience in working on the driven architecture? 
 6:13: Absolutely. 
 6:13: Like in recent project, like, yeah, can you differentiate. 
 6:16: I, I was just, can you differentiate between versus the rabbit versus SQS. 
 6:24: Sure, so, like, talking to about like Kafka and rabbit, who are like say both, both messaging technologies, but these are some different things like Kafka is primarily, distributed event is streaming platform. 
 6:38: it's designed to handle the high volumes of events, and, provides, durable, event storage, and messages are like organized into topics and the partitions and consumers are like, we can say consumers can read or replay even using offsets and like rabbit cue on the other hand is like primarily we can say. 
 7:03: Traditional message broker, like it, it uses the exchanges, a ques, and a routing pieces to route message to appropriate consumer and like it's a particularly useful for the task distributions background jobs and asking one of communic communications building services. 
 7:22: the third one is what SQS. 
 7:26: Yeah, occasionally. 
 7:30: Like we, which stands for like a simple queue service like it's AWS fully managed, messaging queueing services like generally it's used for communication between distributed applications and microservices. 
 7:43: Like the main purpose is to, decouple services so that one service can send a message without, waiting, for like another service to process it. 
 7:56: OK. 
 7:57: how do you make a cough cup consumer item for tent? 
 8:01: Of the consumer is protein generally. 
 8:05: Making a soft the consumer itemb means ensuring that processing the same event multiple times produce the same final result as a processing it once. 
 8:15: Like, in a distributed system, duplicate method delivery can happen, especially when a consumer processor, like a message successfully but crashes before, committing it, it's car offset. 
 8:28: So, The, the, the, the approach I generally follow is like to implement, we can say event level duplication using the unique, event ID and also like, when a, when a car consumer receives that event, it first checks a processed events tracker inport case as well and, to, to see whether the event ID has already been processed. 
 8:52: And if, if the event has already been processed, we quickly skip it. 
 8:56: Otherwise, like we process the business logic and, stores the event ID in the same database, transactions. 
 9:05: If you don't mind, can you adjust your camera to, so that I can see your friends, or if you can move. 
 9:14: I don't see your hand so you can just do the. 
 9:22: No, it's good. 
 9:25: Yeah, I, I just want the, like, you want, OK, just go, it's OK, never mind. 
 9:36: After that? 
 9:38: Yeah, do you know that the stone by CDC? 
 9:43: What CDC CDC, like change data capture. 
 9:50: Mhm. 
 9:51: like, basically it's a technique used to like, capture changes happening in the database such as, insert, update, and delete and operations, like make those changes available to other system is like in the early time. 
 10:06: For example, like, let's take our healthcare application. 
 10:10: like, when, whenever like a department user, like, user creates or updates, healthcare recording post as well, we, we may need to syn synchronize that change, with, with other systems such as like, reporting, auditing and downstream of the services. 
 10:29: So, instead of, continuously polling the database to, check whether something that changed, CBC captures the database changes and publishes that, that has events. 
 10:42: So like one common, there are some different, ways to, like implementing CDC and one common approach is using the theM with Kafka. 
 10:55: Do you have. 
 11:08: So you mostly, where do you, the, the applications that you work done where do you download your application? 
 11:17: like, the recent one or like overall, yeah, whatever, yeah, maybe the one we work with the countryized Python microservices, so we use Docker to, package the application and Quberates for the orchestrations and from the deployment perspective, the application runs on the cloud environments and, I'm familiar with, like using the Qubernes including AWS BTS. 
 11:42: And apart from that, we also use telephone for infrastructure provisioning and infrastructure at school so the environments can be configured consistently. 
 11:54: So your recent project that to deploy you were deployed in EKS with the what is that Wisconsin Department of Services. 
 12:04: But I see that you are using a show in the. 
 12:10: No. 
 12:11: So, you mentioned that you want to the numbers in your resume, yeah, that's OK. 
 12:16: I. 
 12:28: OK. 
 12:31: Let me give you a scenario based question. 
 12:34: So, so sorry, how do you handle, a model is or even different platform or a oneous application even driven platform. 
 12:48: Like. 
 12:49: So I would not recommend converting the entire monolithic application even driven architecture all at once, like, generally I follow those, like the trisic pattern, where we, we gradually extract functionality from the existing monolithic, without disrupting the, the current business operation. 
 13:10: Like, for example, first I analyze the existing monolithic and we identify like the tightly coupled modules, their dependencies, and the, integration points. 
 13:22: then, then like I would, identify, a good candidate, for exactions, preferably like a module that a clear business model is, and, also I would start with expecting the notifications of record processing functionality when independent Python microservice, using fast API. 
 13:43: Initially, the monolithic. 
 13:45: Can, continue handling the main business transactions and, once, healthcare record is successfully created, it publish an event, like such as a healthcare record created and, then we can introduce a messaging platform like Kaa or Eventbridge and the newly created microservices subscribes to that event independently handles, downstream, processing notifications or reporting. 
 14:15: Have you, have you done the caption time by any chance. 
 14:20: OK. 
 14:21: How do you keep the cash, like, and the database consistent? 
 14:27: data is consistent and cash like, so generally cash and the database and database to be consistent, yeah, like generally for maintaining cash and database cons consistency is like. 
 14:42: especially in microservices like we are something, like, use, red is along with the posterior squall like the approach I generally, prefer is the cashier side pattern, also known as the lazy routine, like, for example, suppose. 
 14:59: a departmental user, request, healthcare record, first or fast GPS service check ready, to see whether that record is available in the cache. 
 15:11: If it's available then we return the cache data. 
 15:14: If it's not available, we fax the record from the postcare as well, return the response and populate the res with that data. 
 15:22: And now, like when, when the user updates that healthcare record, I follow like, generally, first is to, update the actual recording post as well, and, once, once the database re transaction is, successfully, committed, invalidate or delete the corresponding radi caching entry, and, after that, then, when the next request comes in, the application fetches the, the latest data like from postcare as well and repopulates the caches. 
 16:13: 00, you said you were gonna inter Chapter 5 also, right? 
 16:18: So, what do, what do you do on the side? 
 16:23: In this project, my, my work was like family as the application. 
 16:29: and the Docker, like, first I work on the Docker pendentization. 
 16:34: Like I work on creating Docker files and, the past CP applications, managing dependencies, configuring, we can see environment variables, and, making sure the application runs, consistently across the environments. 
 16:49: the second one is, the Q18s deployment. 
 16:52: Like, I work with the Q18S deployment. 
 17:01: the code on the infrastructure generally I work with the infrastructure as code concepts, where the infrastructure configuration are maintaining the terraform rather than like being created manually so that helps to, maintain consistency across all all all over the environment. 
 17:20: OK, do you know what this term for saba pattern? 
 17:24: It's what the saba pattern, yeah, or what is it used for? 
 17:29: Oh, see, saga pattern is like a design pattern basically that is used in microservices architecture to, manage a distributed transaction across multiple independent services. 
 17:41: the main idea is that instead of using one large database transaction across, multiple services, we, we break the business transactions into a sequence of, smaller local transactions and Each service completes its own transaction and then triggers the next step, and if something fails in the middle, we, we execute compensating transactions to undo the previously completed business operations. 
 18:11: So what is it? 
 18:13: Triangular pattern Triangular fit pattern. 
 18:18: it's like an architecture pattern used for gradually, modernizing or replacing a legacy monolithic application with newer, independent service without, disrupting the existing business functionality. 
 18:33: OK, so in a triangular migration, who owns the data like while both systems are running. 
 18:41: I think, like my approach would be. 
 18:48: Establish a clear, like a single source of truth for each data domain, like, even the monolithic and the newly expected microservices are like running simultaneously, we should avoid having both systems independently own and update the same update. 
 19:13: So do you know about this term called transaction of work, yeah, like what is the transaction of work gives you and, and what it doesn't. 
 19:27: The transactional outbox pattern is reliability pattern, I think it's used in microservices and same event-driven architecture to make sure that the database changes and event publishing is still consistent. 
 19:43: for example, suppose a departmental user submits a healthcare records. 
 19:48: our fast GPS service needs to do just two things like, so the healthcare records and postcare skill and publish a healthcare record created even to Kafka. 
 20:04: can you proceed, oh, hi. 
 20:06: I'm sorry, I was caught up with other things, so I couldn't I I. 
 20:16: You've got Yeah, yeah, OK, I'll tell you, OK, OK. 
 20:21: So yeah, did I ask you what what is an anti-corruption layer when would you use that or when you add that one. 
 20:29: You don't know that. 
 20:33: I, I know that, but I did not work on that like the ACLA. 
 20:37: Did it, did you, what is it CBC? 
 20:41: I did, yeah, yeah, I did. 
 20:43: He, he knows, he says he knows that CDC, and then he answered. 
 20:46: So practically, have you given some CDC anywhere using your name. 
 20:54: You know, in recent project like, like, implement the CDC. 
 21:02: for, of flex CBC. 
 21:04: Yeah, that's, see, like, for example, I say, like when a departmental user updates a healthcare record, so that change needs to be reflected in other areas, like, suppose, reporting, auditing, tracking, and the downstream like workflow processing. 
 21:25: Traditionally, we can achieve these things, through API calls or scheduled database polling, but That that creates, we can say additional overhead and the title coupling, but with CDC, the idea is to capture database level changes and make them available to the downstream consumer in near like near real time, for a postster SQQL-based implementation, I would use DevaM to capture changes from the, the WAL and publish them to Kafka and Python consumers can like process those events independently and, yeah. 
 22:03: So, what, what, what I describe seems to be like an ETL business, right? 
 22:09: Like what's the difference between ETL and CD like where CC comes to where ETL comes. 
 22:17: Maybe. 
 22:20: like they are, related to ETL and CDC solve like slightly around like different problems. 
 22:27: ETL is like it stands from extract, transform, and load. 
 22:30: Like, it's a data integration process like where we, extract data from one or more sources, transform it, into a required format, and load it into a target system. 
 22:43: Traditionally, ideally used for the bad processing, for example, in our healthcare application, we might extract healthcare records for, post-care as we transform them into the, reporting friendly structure and load them into a data warehouse for lytics. 
 23:00: Oh, CDC on the other hand, you mentioned CDC like when you have the CDC you also set downstream system which is lytic system so. 
 23:15: Again, the question is where the CDC is required and where is required. 
 23:24: Like, I would say CDC is like justified when we need to capture database changes continuously and make those changes available to other systems without repeatedly querying or expecting the entire database. 
 23:41: for example, like, as I told you, like, in our healthcare application has millions of healthcare records, and we have a separate report, reporting or analytics platform. 
 23:53: If we use a traditional batch ATL, we might run a job every hour and every night to extract records, transform them, and load them into the reporting system, but suppose. 
 24:07: The business requires updates information within seconds or minutes. 
 24:11: So running or extraction jobs repeatedly would create unnecessary database loads and processing overhead. 
 24:18: So that's where like CDC becomes useful. 
 24:20: So we capture only the change change records such as inserts, updates, and deletes from post-scale skill, using its the valve, and Dereim can publish those changes to Kafka and downstream consumers can, independently process them. 
 24:38: Mhm. 
 24:40: In this case it was the kaka yeah like. 
 24:45: So where was your doctor, post? 
 24:48: Like where is the solution? 
 24:49: Like is it been involved or is it in content or hybrid? 
 24:54: I. 
 24:56: like, generally in the discussion, the on-prem, like, so Kafka like can be deployed either on the on-prem or in the cloud, but depending on this thing, but in this like we are in, in, in, in cloud, in cloud it was Amazon, Amazon cloud. 
 25:16: So it's made of his ideas space posters. 
 25:20: Is the sauce. 
 25:22: Oh, like Yeah, like, generally, yeah, in cloud-based architecture we use Amazon MSK, which is Amazon managed streaming for the Apache C, and AWS, oh sorry. 
 25:38: So you use, so your source databases, it's in the IDS correct yeah. 
 25:46: And target character as in like input it in data right that is part of AWS is that correct. 
 25:54: OK, so who is the consumer of those fasts and like how many consumer, went there. 
 26:02: In your case. 
 26:06: oh. 
 26:07: OCSL is hosted on the Amazon RDS and Kafka is hosted through the Amazon MSK and on the consumer side we have multiple independent Python-based microservices, subscribing to the Kafka topics using consumer group correct. 
 26:33: So, is it ETS or ETS or or or just playing in the middle you do. 
 26:41: No, we can use Amazon, like, firstly, we can deploy the Python consumer service as container on the Amazon EKS. 
 26:48: Each consumer run as a separate deployment, and we can scale the number of ports, depending on message volume and processing requirements. 
 27:00: You need to be careful about like using the word. 
 27:03: OK. 
 27:04: We are really interested in what you have done. 
 27:08: So we have done this, we have done that. 
 27:12: can, it's like, it's like you are designing a new system and you are suggesting that you can do this, you can do that we will come to that, but I'm only interested in what you did, your team did, and what is the problem that your team faced in that line. 
 27:27: Is there, was there any big challenge in this whole pipeline like the RDS post to look after to, you know, operational challenges that you had. 
 27:37: In building this pipeline, especially when it involves conflict, there are some challenges. 
 27:44: did you face any, any, any challenge that they will have to overcome? 
 27:49: Mhm, yeah, sure, Like I remember one thing like. 
 27:57: One of the important challenges, like in this type of asy processing pipeline is to handle the duplicate events and ensuring the reliable, processing, like, for example, when a consumer process a message successfully but fails before committing its scarf. 
 28:14: Copset so that message, like, be delivered again after the consumer restarts. 
 28:20: So the, the challenge is making sure that the duplicate delivery does not result in the duplicate, business operation. 
 28:28: So in a Python, back end work we paid attention. 
 28:34: to, to, to the reliable back and processing error handling, and the database consistency and also we, we focus on validating incoming data handling the failures and making sure operations like were safe to retract and from a Kafka perspective, the important considerations are are important consumers proper offset management, retire strategies, and the dead letter handling. 
 28:59: OK, so, did you have any like how many topics did you like each table will have transponding topics, OK, like in your case, is that correct, Sometimes you can consult in multiple tables in this topic is it multiple topics or, no, not necessarily like, we, we don't always create one k topic for the every database tables topic like. 
 29:28: we can say design, depends on the business domains, even type or even the volume and the whole downstream consumers like needs to process the data. 
 29:39: OK, sorry, I kind of, just trying to, but you can continue, yeah, I think that's a very good time, so did you tell like, so what we're doing is basically we are filtering candidates so that we can present for our client to tell you. 
 29:57: So we are, we're talking to multiple people and we'll consolidate the our report and you submit resumes and then based on client evaluation also there will be for subsequent one around with them. 
 30:09: So, that's the process. 
 30:11: That's why we are presenting, yeah, yeah, that's all. 
 30:19: Thank you. 
 30:19: Thank you, thank you both of you. 
