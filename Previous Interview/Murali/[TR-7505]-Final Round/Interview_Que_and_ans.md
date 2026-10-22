0:00: Hey, good morning. 
 0:05: Am I audible? 
 0:07: Yeah, yeah, you're audible. 
 0:08: Am I audible? 
 0:09: Yeah, absolutely. 
 0:11: OK, so, You understand? 
 0:15: I think we can take it from here. 
 0:17: We can drop off. 
 0:20: OK, thank you. 
 0:26: Hey Maliso. 
 0:29: Let me introduce myself first, right, and then, I will give you some background on the project and the whole, and then we can go from there, right. 
 0:37: So, my name is, my name is Varun. 
 0:41: I've, joined SMBC in February 2026. 
 0:45: So I'm fairly new to SNBC as well. 
 0:47: Prior to SNBC, I was, with Bank of America for close to 18 years. 
 0:54: So hey something, I think we started the interview go ahead I'll be yeah you're OK. 
 1:04: So, yeah, so prior to SNBC I was with Bank of America for close to 18 years so I came here to build a platform for independent price verification. 
 1:15: So independent price verification is a process run by the finance controllers to independently value the positions the traders hold, right? 
 1:25: So, for example, traders have, their own positions, right? 
 1:28: They do trading, SNBC traders, and they value those, positions. 
 1:32: For example, there is an Apple stock, let's say a particular trader holds 1000, Apple stocks. 
 1:38: The, value for that particular position is whatever the stock price is 200, right? 
 1:44: So it's like that equities like that there is bonds and there are OTC derivatives. 
 1:49: So pricing those is a fairly complex process and traders to price them and value them, all right and what the finance controllers have to do is they have to independently value those positions. 
 2:03: So What, we are doing is building a platform to automate this process. 
 2:09: It's, React, Django, and the database, is the text stack that we're using. 
 2:15: So the role I'm looking for is a senior engineer who's hands-on, who can work on the Django and the data bricks, who can understand the requirements, contribute to the design, as well as kind of work hands-on on the Django and the databas side. 
 2:31: OK, so any questions so far? 
 2:34: No. 
 2:37: If it's up to now, OK, yeah, OK. 
 2:41: All right, so why don't you, do some introduction, right, about your experience, and then we can get into the technical discussion. 
 2:50: Yeah, hi guys. 
 2:52: So myself Moli Mohan, and I'm a 12 years of experienced software developer. 
 2:57: So primarily focused on the Python backend development like using the jumbo, SAPI, F A AI, Flask, worked worked, worked on the Microsoftvice side. 
 3:07: Like currently I'm working with wants to call Mercy Health on a healthcare project like where my main respons is like, developing and maintaining the scalable backing applications using the Python Django. 
 3:20: You framework like I, I work on the API development business logic like authentication, authorization, database integration service to service communication there so that the project follows our microservices architecture like on the cloud side I'm, I'm working with Azure like along with Docker and Communities, for the conronization and deployment. 
 3:47: I also work with like SQL and no SQL databases like including early optimization, performance tuning, like I have exposure so that's fine. 
 3:57: What's your responsibilities, right? 
 3:58: So I know you've worked on all these technologies, right? 
 4:01: So what's the responsibility that you have, you have in the project. 
 4:06: OK, OK, so, majorly, like, as I say that majorly I'm, I'm, back in development side, so I work like closely with our business and technical teams to like understand the requirements and translate them into the, like tangle-based services and rest APIs like on day to day basis like, I work on API design and development like business logic, data validation, authorization. 
 4:31: Authentication. 
 4:32: So why don't you, tell me about one requirement, right, that you have worked on, and, what are some of the design choices you have made? 
 4:43: What are, the pros and cons of those design choices, right, as well as some of the challenges you have faced while delivering that, requirement. 
 4:53: Absolutely. 
 4:54: So yeah, like, I have worked on majorly like I work like like from a design perspective like, we decided like to use like as I say like Django with like Djangore work and follow a microservices architecture. 
 5:09: So like, first of all, like I have to say like for a data layer if I talk about like we use SQL databases for like, transactional data and if I talk like, like the requirement, no, just tell me one use case, one requirement use case of, and just walk me through the steps, right? 
 5:30: What's the APA contract like? 
 5:32: Just any use case right that you have worked on recently, OK, OK. 
 5:36: Use case like if I talk about like use case then exactly like the requirement, is there like was to like expose the, like data, like healthcare related data through a secure rest API. 
 5:50: so that like different, application, like what do you know, consume that, that information. 
 5:54: So first I have like, I would say like I have an understanding the business requirement and all, and after that then I designed the API contract like including the end points like request and response formats, validation rules, and like, property SDV status codes and all. 
 6:12: So how do you get this data? 
 6:15: Where do you get this data from? 
 6:17: Like this data like. 
 6:19: What I have to design for that data, right? 
 6:22: So what your exploring you said you have exposed a particular data set to external applications right through an AP right so what is the data, right? 
 6:32: So can you just talk about a bit more about the data where do you get the data from? 
 6:36: not, so the data has to come from somewhere. 
 6:41: I understand your question. 
 6:42: OK, so just give me some context on the data, like what's the volume, right, what does the data represent, and then we can go from there, yeah, yeah. 
 6:49: So the data mainly came from like internal healthcare systems like, and, and like downstream databases. 
 6:56: So like, in the backing service we received the request through like. 
 7:01: As APIs on like so how does the data come into your database from those other systems. 
 7:07: Like data came, OK. 
 7:09: So like data is coming like from the, if I, like they are, they are, they are coming from like some other sources like for data owned by like others like, like for, for our transactional data, we mainly work with the SQL databases where the application like is stored and retrieve the like information, like required information, and like, for example, like when our front-end application like sends a request, so it, it calls our rest API with the required parameters and and like the general service like authenticates authorizeize and like business layer calls the data access layer which use the like appropriate database connections and like. 
 7:51: query to retrieve the required records and we optimize the queries and like, and use indexes, where like needed so that we can, we don't pull unnecessary data there and once the data returns the records then the, like backing like applies the required business rules and transformations. 
 8:12: And, like, Django rest framework, she, she realizes the like data to adjacent response and like, so, so that that was my question. 
 8:22: So my question is a simple one. 
 8:24: So you get the data on a particular table, right, from external systems. 
 8:29: OK. 
 8:30: So from system A, the data is loaded into your system, right? 
 8:35: How does that happen right? 
 8:37: How does, first of all, the data lands into your system. 
 8:40: The database which you then expose it to the clients. 
 8:43: I understand you make in January a pay call, which then connects to your database and reduces the data, right? 
 8:49: I'm understa I'm just want to understand the end to end picture of how the data lands into your table, OK? 
 8:55: Is it the user uploads the data or it comes from another system. 
 9:00: I, I just want to understand that process a bit more, yeah, and then I can build down further on that, yeah, yeah, so like, for example, I just, let you know, from very beginning, like there's a suppose there was a system with a like, Would be like 4 systems. 
 9:17: Give me your real examples, right? 
 9:18: So you worked on a project, right? 
 9:20: So give me what, what's the system that you've got that thing now that does is that is the internal system, the, the healthcare, healthcare, business entities are using. 
 9:29: So that is the internal system we can say and the organization we can say like those are using the data from system that system would come like into our environment, like through an integration mechanism like, typically AI-based, API based, sorry. 
 9:45: And like free feed or like scheduled data pipeline is there, depending on on the whole system. 
 9:51: So how does, how does this scheduled data pipeline, right? 
 9:54: What's the technology of, technology do you use for the scheduled data pipelines? 
 10:02: OK, OK. 
 10:03: So like, majorly like the, the, I mean, schedule, I mean the pipeline they you, we are using like a hair. 
 10:11: Like, we, we like Azure data factory and Azure data breaks with, with pipear or larger data movement and transformation workloads or like typical schedule pipeline like, Azure data would like trigger the like pipeline based on a, schedule, and I would pick up data from the whole system, like, move it into the appropriate Azure storage or like data layer, we can see and And that like passport could perform the like required transformation there for the data was loaded into the like yeah so like loaded into the target table like we we can say also they like one job hit the pipeline for the scheduler basis so that that is also happening there so so I, I would say like main technologies around the scheduled data pipeline so like. 
 11:05: PDF and for for association and scheduling and and like database like. 
 11:11: First part for for like larger scale like data processing and transformation. 
 11:18: OK, OK, OK, so right, so you got the data into your table. 
 11:21: OK, now you are exposing it to an application, right. 
 11:26: so you said you have, authentication and authorization, right? 
 11:30: You worked on authentication. 
 11:32: So how did you authenticate the application? 
 11:35: OK, so in this case, like, as I say, like the data is coming from, from those data is there. 
 11:40: So for authentication, like, we use a token-based approach, like, the, the client application would, like first authenticate through our organization's identity and access management system, and like obtain an access to that. 
 11:56: And then when the client called like API it would like send send the token into the like and the like authorization had to. 
 12:06: And EPI would like validate and like token checking, and like it was like like it was valid then like not expired that time and like it issued the issue, issued by the trusted identity provider only like other than that like for authentication we have like like. 
 12:28: Like after the authentication, I like so you get the, how do you get the token, so you, you, so you have a request and then how do you just walk me through the process, right? 
 12:42: How do you basically validate that book? 
 12:45: OK, OK, like, as I say, like processes like, current application from there to like identity, it goes to the identity provider. 
 12:55: from where we get the access token and like it hits the jumbo API and from there like token validation happens and from there like rule or permission checks are there. 
 13:06: Which goes into the like business logic and then to the database. 
 13:11: So that is the so when you say checks right, can you elaborate a bit more what those checks are? 
 13:18: How do you assign roles? 
 13:20: Yeah, so basically, like, for example, like we, we could, we, we have like, roles like admin provider or he. 
 13:28: The users, so we, we, which, which we call authorization here like in in the, like, government, scenario. 
 13:37: So each rule would like have specific permissions and, read only like user might be allowed to, you know, retrieve them and so where do you associate this role with the tax and access for that. 
 13:49: OK, so, like, I have to, like, for, for, I would say like, the role is, the role information is typically associated with the identity and, and in the identity provider, and the identity provider like includes the, like relevant rule or the permission information as well as claims in, in the access to. 
 14:12: like, like, for example, like if a, user has a provider rule and that token can contain like a claim, indicating that rule, so, so when, when our Django API receives the token, it validates the token and reads those claims, and then our Django permission layer like, uses, those, claims to, you know, determine like, like, what the user can access and Like, maybe, read, read only rule might have, you know, permission to to drive data but not create, of course, like update reports. 
 14:47: So that is the exact, how like we are getting more like rules are working here and that's how like that's what associated with the authentication. 
 14:58: OK. 
 14:59: All right, Muli, I think I'm done with the interview. 
 15:02: so do you have any questions for me? 
 15:04: Right now, like, But then, thanks for your time, and yeah, I'll, talk to somebody and give him the feedback, OK. 
 15:17: Thanks, I don't you you can I contact with you. 
 15:25: I start pushing here 
