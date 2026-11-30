0:00: Are you? 
 0:03: I'm doing, I'm good. 
 0:04: Hi, how's your day going? 
 0:06: it's good. 
 0:07: How are you? 
 0:10: I'm good, always busy, but you know, it's, it's good. 
 0:14: It's Friday, so yeah. 
 0:18: I think we might have one more person joining us so we can go ahead and get started. 
 0:21: I'm just gonna introduce myself and then I'd love to hear a little bit about you and what you've kind of been working on recently. 
 0:27: Sure, sure. 
 0:28: So like I have around 13 years of experience in software development and, primary focus on the full stack engineering backend development and the cloud-based application architecture. 
 0:39: And my core technical skills include the C.NET, Python, React for the front-end graphQ rest APIs, SQL databases, and AWS. 
 0:51: Also, I have like experience with the Cubans, distributed, systems and building the scalable enterprise applications, and, recently I worked for the Liberty Mutual as a like lead full stack engineer like. 
 1:05: well, my responsibilities include, developing insurance applications, designing the banking services, integrating, data from, multiple systems, and also maintaining the application reliability, and, like, one of like my key project is, insurance data reconciliation platform like the objective is like to, basically validate policy information, received from different upstream system and identify the missing records, duplicate entries and the data mismatches, and on the back end side like I worked with the Python Pandas, fast API and the Sy, while, AWSS 3 is like, used for the, file storage and reconciliation output and also, regarding the, the stop loss platform like, it's like I worked on the stop loss, platform also. 
 2:04: Hi, Jonathan. 
 2:05: Good afternoon. 
 2:09: Hello, how's it going? 
 2:13: good, good, thank you, for sharing a little bit, I'm, I'm Courtney, I'm Courtney. 
 2:19: I'm a software, senior software engineer to, the tech lead of Polymer Initiative, in the job loss at Symetra, so I've been with them for about 6, almost 7 months now. 
 2:32: my, my main background, has been in full stack development at scalable, solutions, With a focus on architecture most recently. 
 2:43: So I will let Jonathan share a little bit about himself and then we can get started. 
 2:47: Right, Jonathan Savage, go by JD, full stack, senior engineer, been with Metro for about 9, this back, and, came over to the new Hallmark team from the claims team. 
 3:04: Yeah, if you just wanna, I, I'm sorry, I just said like read just a high level summary of what you just told me about what you've most recently been working on in your tech stuff, sure, sure. 
 3:15: So like, basically, and more, in my like most recent work, like, like primary focused on the insurance application development, particularly around the job loss platform and the related data processing workflow. 
 3:29: So like as I told you earlier, like on the back side I like Been working with the the Python past GPS still helping me and find us for the developing services, processing the insurance data, handling the reconciliations between different systems. 
 3:45: Also like work with the C and the.NET like for the back end services and the AP development and on the front end, like, I've been using React to like build the user facing components and, integrate, them with the backend APIs and, for like the data storage. 
 4:00: I work with the Oracle and their school server on the cloud side and I also use the AWS services, particularly S3 like for the file storage and the data processing workflow and. 
 4:11: from a like architectural, standpoint, like my focus has been on, building the modular services, designing their APIs, handling the system integrations, improving application performance, and, making sure the stop loss platform remains scalable and, maintainable. 
 4:33: Sounds good. 
 4:36: I'm curious, just, because you, you mentioned GraphQL, before, I, I need to give you a little exercise just to see how you, work your problems, etc. 
 4:44: but, out of my own curiosity, can you give me a little bit more details on your experience with GraphQL and what you've used it for? 
 4:51: Sure, sure, like talking to like the graph tool. 
 4:55: So like, maybe I'll use graph to for like building APIs and handling the, data communications between the front end and the back end application. 
 5:03: So, in the insurance domain like. 
 5:05: Particularly for application like a stop loss platform. 
 5:09: So like, we have different modules dealing with the policy information or claims, employer, or details, or even like reimbursement data. 
 5:19: So, like one of the challenges with the traditional RDP is that like. 
 5:26: Sometimes the front end needs to like make multiple API calls to get all the information required like for a single screen. 
 5:34: So but like with the graph tool we can solve that like by allowing the front end to request exactly. 
 5:40: The data it like needs like through a single query and like I have like worked with defining the graph quill schemas, creating queries and the mutations, implementing resolvers and integrating the graphQuil APIs with React application like for example. 
 5:59: in a, in a stop loss application, like if a user wants to view a claim, like it's policy details, employer informations, and reimbursement status, we can expose those related fields like through a graph to a query like rather than, having the front end cause multiple risks exports. 
 6:18: also like work on handling the nested data, the input validations, error handling, and optimizing resolver performance to avoid like unnecessary database calls. 
 6:31: Can you give me an example of what an unnecessary, database call would be and like what just an example of like every where it would optimize and graphQL would actually be really, really helpful. 
 6:42: Sure, sure. 
 6:43: So rather than like where it would, so let's say like a user opens a claims details page, OK, so they need to see the claim information. 
 6:53: Or member details or even like policy information. 
 6:56: So with the rest-based approach, the front end might call separate API like for the claims or member details or like a reimbursement status. 
 7:06: So like now one common issue is like the end +1 query problem. 
 7:10: Like, like suppose we are displaying the 100 claims and like for every claim. 
 7:16: The resolver separate, separately queries the database to like, fetch, fetch the associated policy details. 
 7:22: So that means, we could, end up, making 101 database queries instead of like fetching the required data, efficiently. 
 7:32: So to avoid that, like I would use a technique like batching and caching, for example, data loader. 
 7:38: So it collects the multiple requests and patches the, the related records in a single, batch query. 
 7:46: And we can also optimize the database query like by selecting only the record columns instead of like fetching complete record so. 
 7:56: The main idea is to reduce unnecessary database round trips, avoid duplicate queries, and improve the overall response like time of the stop loss platform, especially when we're dealing with a large volume of claims. 
 8:11: OK, OK, I appreciate you answering those questions. 
 8:15: I'm gonna share, two links. 
 8:19: OK. 
 8:21: Well, actually a lot of my friends, OK. 
 8:25: Yes. 
 8:35: OK, so if you click on that one link, and then bender data, yeah, yeah, me too. 
 8:41: And you can use any sandbox you want. 
 8:43: You don't have to use this, sandbox you can use any language you want. 
 8:47: this is more just for us to get a feel of how you approach problems and, how you encode this to, solve the problem. 
 8:55: So if you could talk out loud, just like when you're, implementing it, the only thing we do ask is if you don't share or you can use AI as much as you want. 
 9:03: You can use Google, any resources at your, you know, as much as you want. 
 9:09: Just don't explicitly type in the exact question to AI. 
 9:14: That's the only thing we ask that you don't use it for. 
 9:16: But, if you could share just the window that you have this, whatever sandbox you choose open so we can see kind of how you work through the problem, that would be great and take your time. 
 9:24: Give me a second. 
 9:25: Should I like share my screen first? 
 9:28: Yeah, yeah, that would be great. 
 9:33: Jamie, do you have anything else to include preliminary before we do the exercise? 
 9:41: You know, I think we're good some exercise, but I do, yeah, I definitely have some questions afterwards. 
 9:46: Yeah, it is visible, the skin. 
 9:58: Hm. 
 10:09: So if you scroll down, you'll kind of have a little bit of more details around the, the test. 
 10:20: In the commented about sections, it should give you a little bit of instruction. 
 10:26: any preferred language or should I done in C? 
 10:34: should I use Python? 
 10:37: If, if you're more comfortable tight on this thing. 
 10:39: No, like, I'm like comfortable and she travels so I don't need in this, OK. 
 10:45: OK. 
 10:49: Just give me a second. 
 10:50: I'll go through all the codes and the stuff. 
 10:57: if you go to the main, yeah, that's where it's essentially. 
 11:02: And then it gives you an example of if it was just one. 
 12:25: I can see the sample to show the completion percentage of 75% and before like, I start, I'd clarify a few things like should the completion percentage like be calculated as completed task divided by the total task. 
 12:46: What, what was your last question? 
 12:48: I'm sorry. 
 12:49: like, should the completion percentage be calculated as completed task divided by the total task? 
 12:55: No, so it's, it, I'm not really concerned about, completing it or actually running it. 
 13:00: I kind of just want to see how you think through, coding it. 
 13:16: OK, then I will focus on making the transformation logic clear and easy to maintain rather than spending time on execution and like I will break the problem into smaller parts. 
 13:27: First, I will like it read through like each vendors submission, then map the ID, employer name, status into their corresponding display, OK. 
 13:53: And at the bottom there's a sample output. 
 14:00: It does, it does provide a simple pull up, yeah, right, right there above that to do your implementation goes here, so. 
 14:09: Each record should display. 
 14:13: You know, 75% complete, that the formatting needs review and that needs. 
 14:20: Yes, they did it. 
 14:23: So basically if you go, if you go up to what's being passed in. 
 14:28: In the actual function Those fields need to map to that output. 
 14:33: So when, when you map those fields, there's two different classes. 
 14:37: The top one is what's being passed in, so it's the vendor data that's being passed in. 
 14:42: And then the second class is, would be our internal, like what, what we want it to look like and you need to manipulate those columns and map them correctly in order for the output to look like that output example on the bottom. 
 15:43: first, like I'm creating an empty list like where I will store the transform report records. 
 15:56: What, what was your question? 
 15:56: I'm sorry. 
 15:57: No, no, like, first time like creating an empty list like where I will store the transformed records. 
 16:04: I appreciate you talking through it. 
 16:20: And a fever. 
 16:23: I'm sorry? 
 16:25: I like that you thought about the null exception. 
 16:30: like, I'm like checking whether the input list is null, like if there is no vendor data, I simply return an empty list instead of like allowing a null reference exception. 
 16:44: OK Now, like I'm reading through each vendor records and I'm also like checking whether an individual record is not. 
 17:16: If it is, I skip that recording and continue with the next one. 
 17:52: Here I'm getting the task list like from the vendor record. 
 17:56: If the task list is null, I'm replacing it with an empty list so that the remaining calculation works safely. 
 19:12: No, I'm like trying to calculating the total number of tasks and I'm counting only those tasks that are like not null and have the latest completed property set to to. 
 20:00: Now trying to calculating the completion proof percentage. 
 26:35: Training and technical difficulties. 
 26:37: I'm sorry? 
 26:40: I had technical difficulties, so I'm sorry. 
 26:42: You guys couldn't hear me right now. 
 26:44: Yeah, yeah, I can hear you. 
 27:27: No, go ahead, go ahead. 
 30:29: Are you a fan of like? 
 30:32: Oh, yeah. 
 30:36: Thank you. 
 30:39: Yeah, basically, they are like, my approach is here like to keep the implementation simple and I'll do like first analyze, initialize the result, list, and evaluate the input. 
 30:53: Then I read through each vendor record and handle, the null records and also like for every record I calculate the total number of tasks and the number of completed tasks like based on those two values. 
 31:05: And then I calculated the completion percentage, making sure like I handle the zero task scenario. 
 31:12: After that, like, I, I map the vendor fields into the, internal application, in the, model and including the status and receive data. 
 31:21: Then like finally I add each map record, to the result, list and return it. 
 31:30: But I, you know, I, I'm very, yeah, go ahead. 
 31:39: Oh Is it running? 
 31:44: I think it did run into an error. 
 31:46: I And my one call. 
 31:57: Interesting Python needs a name and or C needs a name. 
 32:06: I was, I thought, yeah, I was, I was wondering if there's for me. 
 32:10: Basically so you need to pull it out. 
 32:14: But that's all. 
 32:18: So what the code that you created instead of like putting it inside of it if you pull it out so that you know in or whatever name but I, I think that this answers the question. 
 32:28: Go ahead, Jake. 
 32:29: No, I was gonna say in the sake of time, I think that's good, yeah, I agree. 
0:00: One question. 
 0:02: can you explain to me just like very quickly, like why you decided to, do the switch statement like that for the statuses instead of just do two strings? 
 0:11: see, like, basically, yeah, yeah, like, what I do, like, I, I used to switch a statement because like we have multiple possible status like in the top loss platform. 
 0:21: So each status needs to like map and like, specific readable value. 
 0:26: So like, it keeps the map thing clean and, just like easy to maintain and. 
 0:32: If we like introduce a new status letter, like we can add another case like without making the code comp complicated and we could also use the multiple FL condition but like our preferred switch here because we are comparing one variable against multiple possible values. 
 0:46: That's all like a use switch. 
 0:49: OK. 
 0:50: No, that's, that's pretty much all I, I, I appreciate you going through the exercise, Dream job. 
 0:59: I have, I have, I have a few questions, but I'll let JD go now. 
 1:02: I feel like I've, I've asked him. 
 1:04: I'm sure he has, yeah, so really interested in the, stock side of things, yeah, screen, so kind of the claims document processing platform, kind of walk me through the architecture, yeah. 
 1:22: so talking to the like, about the architecture perspective, so like if in this top loss platform we have the claims document processing workflow and like we design it using the layered architectures with react on the on the front end and.NET, and the Python services on the back end EWS for the cloud infrastructure. 
 1:43: start, starting from the front end. 
 1:46: We use React to provide the user interface like where the users can upload, the, the claim documents and view claim details, check processing status, and review like any validation errors. 
 1:59: On the back side like we have the.NET APIs and the handle the business logic, authentication, authorizations, communications within the different services. 
 2:07: We also use the Python for the document processing, data extractions and the validation for document storage. 
 2:14: We use, S3 whenever like a user uploads a claim, document. 
 2:20: The file is stored, in S3, and we trigger the as synchronous processing. 
 2:24: Work through like rather than making the user like a wait for the entire process to finish. 
 2:30: And the processing service like reads the document, extract the relevant informations, validate like the fees, fees such as like the policy numbers or also the claimant informations, coverage details and claim amount. 
 2:45: Also check the, the data against our like internal records. 
 2:50: And we also have the database integration to like store the claim me data processing status expected informations, and the, the validation results. 
 3:02: And like for communications between services we use APIs and as single messaging where appropriate. 
 3:09: So these help us keep document processing separate from the the main applications and handle the large larger workloads like without affecting the user experience and, and last, the react application derives the processing status and displays the result to the users, and if there are like, any missing or intetives, users can review them and take like the corrective actions. 
 3:36: Yeah, so how did the document detection and extraction work? 
 3:43: let's see, the stop in, in the topless, claims processing platform, the document extraction process starts when the user uploads a claim document. 
 3:53: Like, first we store the uploaded document in AWSS 3. 
 3:57: And once like the upload is complete, we trigger as signal processing workflow. 
 4:03: The first step is like document detection. 
 4:06: Like we identify the document type and whether like it is a claim form, form or the medical bill invoice or like supporting document. 
 4:14: Then we use Python-based processing service along with OCR to extract test and the relevant information for the document. 
 4:24: For example, in, in the stop, stop loss scheme, we expect the fees like policy number or like the claim amount, service dates, or any, provider information. 
 4:36: After the extraction, we evaluate those fees like against our existing policy, and claims regarding the databases. 
 4:45: We also check like for, missing information, incorrect formats and the duplicate documents. 
 4:52: If everything looks good, the expected information is saved and moved available to the claim workflow, and if something is missing or like confidence is low, like we flag it like for manual review. 
 5:05: apart from that, we also maintain processing status and error logs so the users can tag the documents through the entire process. 
 5:13: So yeah, like the main idea is to reduce manual data entry, improve the accuracy, and also make make claims processing faster while keeping a human review process like for exceptions. 
 5:28: Was there any LLM integrated into this flow? 
 5:34: Like we have explored LLM integration in the top claims document, workflow, particularly for the handling semi-structured documents like the traditional OCR process extract types, but an LLM can help us understand the extracted content and identify the relevant information even like when documents have different layouts. 
 5:55: Like we can use a structure, structured Jason response so that our back end service can consume the accepted information. 
 6:03: However, like, I, I will not rely entirely on the LLM for the critical team, decisions. 
 6:09: We still perform validating against our databases and business rules and anything like uncertain goes through the manual review. 
 6:19: Sounds good. 
 6:20: how are you, Agent-huh, AI or what's it called, sorry, I'm 5 agent assisting development. 
 6:30: I'm using, yeah, yeah, like we are looking at the agent-based we are, mainly from the perspective of, automating repetitive step and stop loss how are you using like cloud or in your day to day. 
 6:45: yeah, we use cloud co-pilot like in my day to day, development like I use tools like the cloud, co-pilot IGPT to improve the productivity. 
 6:55: Like, for example, like while working on this top loss platform, I use cloud and the co-pilot to help the code solution, debugging, generating the unit test cases, reviewing the existing code and understanding the complex code basis. 
 7:09: Also, like, use them when working with API integrations react components in the Python, services, but, like I don't blindly accept the generated code. 
 7:22: I, I first like review it, check the logic, consider security and the performance, and like make sure to follow like it follows, like our projected standards. 
 7:36: I think. 
 7:38: Answered all my questions. 
 7:42: Could go into, I mean, kind of covered event-driven architecture. 
 7:49: what's defensive programming? 
 7:51: Oh. 
 7:54: Basically, defensive programming means writing code in a way that anticipates potential errors or unexpected inputs instead of like assuming everything will always work correctly. 
 8:11: Fail first. 
 8:13: Do that. 
 8:14: Let's say you, coded your, you know, check for Noel and, and then fail out first. 
 8:19: OK, so what about Let's say you have two senior architects that strongly disagree. 
 8:27: One wants a bank-driven microservice. 
 8:30: One wants a modular monolith. 
 8:34: how would you facilitate making that decision? 
 8:38: generally. 
 8:40: Like, I would first make sure like we are not turning into it a personal or a technical preferences discussion. 
 8:48: Like both architectures have advantages. 
 8:51: So I would bring the dis discussion back to the actual business requirements of this top loss platform. 
 8:57: Like, first I would ask both architects to explain their reasoning. 
 9:04: the person, like proposing, microservices might be concerned about independent scaling, deployment, flexibility and service isolation. 
 9:15: And the person proposing a modular monolithic might be focused on like, simplicity, easier maintenance and reduce the operational complexity. 
 9:25: Then I would evaluate both approaches against a few common criteria like the the first one is scalability, performance, development complexity, deployment requirements, operational cost, and long-term maintainability. 
 9:41: and, like, for example, like in a stop loss platform, claim processing, document extractions and, the policy management have the different workload workload. 
 9:53: So document, processing might benefit from asy even driven processing by some closely related business operations like, could remain within the model application. 
 10:05: So I would consider, also consider a hybrid approach rather than forcing everything into one architecture. 
 10:12: So, if, if we, like have, like disagreements, I would suggest building a small proof of concepts around the one critical workflow, comparing performance, complexity, and operations. 
 10:26: Then finally, I would, document the trade-offs and make the decision based on like, reasonable results and the business needs. 
 10:35: Thank you. 
 10:37: Anything else, Courtney? 
 10:39: Yeah, I, I just have a couple and then I wanna give you a, a chance to ask us any questions, you might have. 
 10:46: but I do also appreciate the fact that you did that, not only like checking, that if it was normal, that you knew that, that it would come back and, you know, sometimes it would come back if you didn't check for that. 
 10:57: And, I guess I, I have a few, just, just like 33 questions left. 
 11:03: I wanna know, Can you explain one specific design pattern and when would, you know, it would be beneficial to use that design pattern versus like, OK, this doesn't work for this scenario. 
 11:16: So, like talking to her like the design pattern, basically one design pattern I would talk about is the strategy pattern. 
 11:23: Like I have found it useful when we have the multiple ways of performing the same operations, but we want to avoid putting too many conditions or like if there's a statement into one class like. 
 11:34: , like, for example, we deal with different types of claim documents such as the claim forms, medical bills, supporting documents. 
 11:43: So each document type may require the different validation of the processing logic. 
 11:47: So, instead of writing one large class with the multiple health condition, I would define a common interference. 
 11:55: Let's say, like, let's say, ID document processor and, implement separate class for like each document type. 
 12:03: For example, We could have a claim, claim form processor, medical bill processor, and supporting document processor. 
 12:12: At runtime, based on the type of, we select the appropriate processor and the, executed logic. 
 12:19: So, the biggest benefit is that when, when we introduce a new document type, then we can like add another implementation without significantly change, changing the existing code and It makes the application easier to maintain test, and, extent. 
 12:36: And now, I will not use the strategic pattern everywhere. 
 12:40: For example, if you only have one simple validation rule, there is no expectations or like the additions variations or introducing, multiple, interfaces and classes like would add unnecessary complexity. 
 12:55: So a simple method of conditional statement would be sufficient. 
 12:59: So my approach is like used to do use design pattern when they solve an actual problem, not just make the code look more sophisticated. 
 13:11: OK. 
 13:12: That's a great answer. 
 13:13: my answer is just, Honestly, out of my own curiosity, so say if you, I, I notice on your resume, you do have experience with link and SQL. 
 13:22: So say that you have like 50 filters that you need to bring back on one page, but those 50 filters are sitting in multiple tables in your SQL. 
 13:31: And in your database, would you, which one would be a, a less time to bring that back to the user? 
 13:37: Like the run time and how much time it would take to bring that data back to the user? 
 13:41: Would you write a stored procedure or do it through SQL, or would you do it through link and bring it in through the back end? 
 13:47: yeah, like, yes, I would definitely consider the, like the stored procedure, like, but I would not automatically assume it's always always faster like. 
 13:56: it depends on the query complexity indexes joints and how frequently that data is like requested. 
 14:02: like, example, let's say, we have a page to display 50 different filters and, the data is like coming from multiple tables such as, assumes policy, claims, employer, and submissions. 
 14:15: So my first approach would be to understand the relationship between those tables and write an optimize ethical que query using appropriate joints. 
 14:25: And if, if, if the query is complex and reused frequently, I would consider putting that logic into the stored procedure. 
 14:34: So this keeps the database logic centralized and can reduce unnecessary database round trips. 
 14:40: And, I would, also make sure the joint columns are like properly indexed, avoid selecting unnecessary columns and look at the, execution plans to identify expe expensive operations. 
 14:56: from an application side, using C and the, link, I would avoid making separate database calls like for each filter. 
 15:07: Instead, I would, retrieve the required data in one optimized query and map it into the, the response subject. 
 15:14: And, if the 50 filters are like, are relatively static, I might also consider caching them to. 
 15:23: avoid query querying the database every time the user, opens the page. 
 15:31: Very nice, very nice. 
 15:33: I can, we can talk about the internet and I do all day, but the last question I have before I turn it over to you, can you tell me a little bit about dependency induction and why it's important? 
 15:44: dependency. 
 15:46: Like dependency injection like a design principle like we are, like instead of class using it sorry I'm sorry, sorry, go ahead, sorry, go ahead, no go ahead, yeah, like it is like a design principle where like instead of a class creating its own dependencies we we provide those dependencies like from outside, like, let's say, we have a clean service that needs to access. 
 16:15: Claim information from the database. 
 16:17: So instead of creating the database repository and directly inside the claim service, using a new, new keyword, I would inject an interface such as, the eye claims theory to the constructor, and, In CSR I typically configure this in like the dependency injections containing program.cs. 
 16:41: So the main benefit is loose coupling like our claim service does not. 
 16:47: Need to know how the database repository is implemented. 
 16:51: It only depends on the interface and, another advantage is, testability. 
 16:57: Like, during unit testing, I can, ingest a mock repository instead of like connecting to actual leaders, and, it also makes the application easier to maintain because, we can change the underlying implementation without like modifying the business logic and. 
 17:15: And dotnet, we normally use the three dependency injections lifetime like, transient, like to, create a new instance every time it, it's requested, like creates, creates one instance for STTP request and the single time like creates one instance like for the application's lifetime. 
 17:39: Yeah, that's a great answer. 
 17:41: do you have any follow-ups, Jie? 
 17:43: No I, I think I'm, I think I'm good. 
 17:49: OK, well, I do have one last question. 
 17:51: Can you tell me, like something that you're most proud of, like, the, like, you know, I built this. 
 17:55: I was part of building this, and, probably the most favorite thing that you've accomplished. 
 18:01: absolutely, like, most recently, like, I would say one of the, like the things like I'm most proud of the being is a part of the building and insurance claim data processing platform. 
 18:15: basically, the challenge, challenging part was that, we were like receiving data and the documents from multiple sources and the information was not always consistent. 
 18:27: So there were like issues with, with the missing fields, duplicate reports, and different documents formats. 
 18:34: So I was, involved in designing the banking processing tools, developing APIs. 
 18:42: implementing the data, validations and integrating the different services. 
 18:47: So one thing I particularly focused on was making the document processing as synchronous. 
 18:54: We use AWSS3 like for the documented storage and the back end service to extract, validate and to process the information without making users wait for the entire operation. 
 19:08: We also worked on improving error handling and making sure that the information is requiring additional attentions were like routed for the manual review. 
 19:17: And what made me proud was seeing how could like take a process. 
 19:23: That involve a lot of manual effort and make it more structured and efficient and I also enjoyed the architectural side of the world because I was not just writing the code. 
 19:35: I was thinking about the scalability, maintainability and how different components like would work together and also. 
 19:44: let me, explain my end to end experience with the Accurate applications. 
 19:48: Like in this project we use the Angular as a front-end development, ESP.NET, like the core web API and C for the backend development and the SQL server as our database. 
 19:59: So, in this project. 
 20:01: Like, like, suppose we are, we have a like a user wants to create a new transaction in activated application. 
 20:09: So, first on the front end we develop, like an, angular applications where like users could enter the transaction details such as the customer names. 
 20:20: Or transactions or descriptions and other required. 
 20:23: So once like the user clicks the submit button, angular validates form and sends the information like for the back end to an STTP post requests. 
 20:31: And on the back end we have the ASP.NET core web API controller that receives the request from, from the controller then. 
 20:40: Like we call the service layer and we implement the actual business logic. 
 20:44: So here, like, I created the whole program and also the transaction, like the transaction part was also like created by me. 
 20:51: Like once the transaction is saved successfully, the API returns a response in the GSM formats including the transaction ID and it, current status. 
 21:02: That's really neat. 
 21:03: I love that it was amazing there too, huge fan, but. 
 21:07: That's all I have. 
 21:09: genuinely great to meet you. 
 21:11: thank you so much for going through the exercises. 
 21:13: And do you have any questions for us right now? 
 21:16: Oh, yeah, absolutely. 
 21:16: Like, my first question is, like, after this round, is there any technical, or any Other round for for the room? 
 21:27: I think in my opinion, you'll, you'll hear feedback, but, you'll at least have one more round after this. 
 21:33: Sure, sure, and this will be a technical one, right? 
 21:36: Yeah, yeah, this is, this is your last technical one and the last one I believe if you do have it would just be to, it's like a meet and greet like culture wise, and, I'm also curious about the current architecture, like how much of the stop loss platform is built around the.net and react and, are you moving towards more human-driven microservices or like keeping a modern architecture? 
 22:02: I would say definitely we're we're doing modern architecture right now so we're building this from the ground up which is the coolest part about it in my opinion so we've, we've kind of been both of us have been here from the very beginning, And we went from like, you know, evaluating accelerators because the timeline is kind of, you know, there's pressure for the timeline. 
 22:26: So I think that ultimately we decided that, working in-house and internally is the best way to go for our document processing portion of it. 
 22:33: We decided on Angular right now front end. 
 22:37: React is definitely a dis discussed, but, I think for what this platform is going to do, Angular was, the best decision, in my opinion. 
 22:47: other than that we're using.NET, and we have two different, prototypes right now. 
 22:52: We only, just released it that, so we're very early stages of the project, you know, TScript, you share all of, all of those good things, S3 buckets, and it's, and your dev ops, so I'll let JD share more if he wants to, but that's essentially we're in the very early ages or early stages of this project, so that's the fun part of it. 
 23:14: It'll be event driven and so the document processing prototype is event driven as 3 event bridge and it's fun outland does, and so we'll also try to integrate with another team's document processor that'll probably be the. 
 23:30: To Metra's sad solution for document processing, but, we'll have harden that out. 
 23:35: We'll have our own document processor to process things that it can't do in the meantime and then kind of migrate over. 
 23:42: but yeah, so we're still at the very beginning stages. 
 23:45: We don't, we're just gathering business requirements. 
 23:48: We really don't understand how this thing will work entirely at the end, like how many microservices we'll have, I'm using fast API for the document processing side of things, and then Python for the, the lambdas. 
 24:03: But yeah, it's, there's a lot of architectural decisions to be made. 
 24:08: Yeah, that's like really interesting, and I actually like the approach like you are taking this problem of platform using three events like with the event bridge and Landa makes like the sense like for keeping the processing and asynchronous and loosely covered. 
 24:27: Anything else? 
 24:28: no, not from my side. 
 24:33: No, female, female. 
 24:36: Yeah, well, hopefully, have a good rest of your day. 
 24:41: Oh, same here, same here. 
 24:42: Thank you. 
 24:44: Thank you Jonathan. 
