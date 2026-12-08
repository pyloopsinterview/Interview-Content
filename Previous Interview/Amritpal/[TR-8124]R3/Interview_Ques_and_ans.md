0:00: , am I visible? 
 0:03: No There you are. 
 0:07: Good to see you. 
 0:09: OK. 
 0:10: I'm going to draw today. 
 0:13: Do what? 
 0:14: You're not blurred out today, so. 
 0:15: I know. 
 0:17: I feel a little blurred. 
 0:18: No, I just came from the chiropractor, so I'm a little, I don't know. 
 0:23: I feel like I've. 
 0:23: All right. 
 0:24: Had my bearings, but here we go. 
 0:26: OK. 
 0:27: Thank you. 
 0:31: So I appreciate you coming back again, Amri. 
 0:34: so we're waiting for an individual from our side, Craig Dunford. 
 0:39: Craig will be joining, and this is really just to give Craig an opportunity to kind of just ask some questions to get a feel for, you know, your skill set and what you bring to the table, Just to kind of give you a little, while we're waiting for Craig, I'll give you kind of a little bit of a quick insight on, Craig. 
 0:56: So Craig is actually the head of our development in our, Canada branch. 
 1:02: So he's up in Canada. 
 1:04: we have a, a, a small, we have a fairly small team. 
 1:08: I shouldn't call it small, it's medium sized team up in Canada of developers that develop within our technical stack, And, you know, developing within different projects within our overall portfolio. 
 1:22: Mhm. 
 1:24: So with Craig's experience and knowledge of our stack and what it takes to kind of live and breathe within our organization as a developer, we really wanted to give him an opportunity to kind of get a sense as to what skills you're bringing in the door. 
 1:39: so that's really what today is about. 
 1:40: Shouldn't, I, I highly doubt it'll take the full 30 minutes, depending on how many questions that Craig has. 
 1:48: I won't give you the, the summary again because it hasn't changed since you and I talked yesterday, so it's the same. 
 1:57: so whenever Craig joins, there's Craig. 
 2:01: Good afternoon, Craig. 
 2:02: good afternoon, Craig. 
 2:03: Hey, how are you? 
 2:04: How are you doing? 
 2:05: Oh, I'm good, great. 
 2:06: How are you? 
 2:08: But So, so, Craig, I've kind of, given Ari that kind of a heads up of kind of what role you play and where you're at in the organization. 
 2:19: we, you know, me and the other, single-family housing and mortgage folks. 
 2:24: I've interviewed Amory yesterday afternoon, so we wanted to give you an opportunity to kind of throw some questions at him and get a sense yourself, what skills he's bringing to the table. 
 2:33: So I'm gonna hand it over to you. 
 2:35: He's already heard my summary of kind of where we're at and what the project is about. 
 2:39: So, I'll let you just take it from here and we'll, we'll let him ask questions afterwards. 
 2:45: Sure, sounds good, yeah. 
 2:46: So I can introduce myself. 
 2:48: I'm Craig, I'm actually up in Canada. 
 2:52: yeah, so I oversee a lot of our development in North America. 
 2:57: yeah, I'm mostly focused on Python and, and back-end, work, but I do some front-end stuff as well. 
 3:04: So, you got a chance to, so Carl Meegan was part of the discussions yesterday, is that right? 
 3:10: Yeah, OK, perfect. 
 3:11: Yeah, kind of give me a little heads up. 
 3:13: Might be good. 
 3:14: You wanna give me a little overview? 
 3:15: I've been looking at your, resume a little bit, but a little bit of your background, high level, so I see you've had kind of lots of roles. 
 3:24: I haven't looked at them super in depth, but kind of like broadly your experience, what kind of stuff you've worked on and that kind of stuff just to start. 
 3:35: sure, sure, right. 
 3:36: So, I'm Amrit and I have around 13 years of experience in software development, like, major focus on Python backend development, also in Full stack and the enterprise integration. 
 3:48: my core technical expertise is in Python, Django, fast API, or STPS development, SQL, and, microservices. 
 3:56: Architecture on the front end side like I've experienced with the UGS like JavaScript and also on React as well, most recently, like I worked for like discussion Department of Health Services as a principal Python developer, like here I was responsible for developing the back end services using Python. 
 4:18: Fast API, building rest APIs, implementing the business logic, integrating posts databases, and, connecting different enterprise applications, and I also work, with the Django for the backend application modules, including database modules, ORM queries, serializers, request validations, business logic. 
 4:41: On the front end side I collaborated with the VGS developer, to integrate APIs and troubleshoot the application workflows, and I have also experience with the AWS Docker, Cuban8 CICD power plants, and, also on the AI side using Rag G AI, so yeah, that's pretty much about me. 
 5:03: Well it's probably like the largest scale application like measured in, I don't know, TPS like request per second, and I don't know how you want to measure it, but like, we deal with some fairly high scale. 
 5:17: Stuff from time to time. 
 5:18: Some things are not, but obviously some things are, so what have you dealt with in the past, and then kind of an extension to that. 
 5:26: What unique issues have you found at scale? 
 5:30: How have you solved them? 
 5:33: That kind of stuff, yeah, like in, in my recent projects, like, particularly with, the discussion department, like we had enterprise level workloads, where, API performances, database efficiencies, and reliable data processing were important, and like, from the back end perspective, our focus on making sure APIs can handle concurrent requests efficiently. 
 5:56: For example, with the Django, like I pay attention to the asynchronous processing where. 
 6:02: appropriate, efficient database connections, management query optimizations, and also avoiding the unnecessary database calls, with the postpay as well, I'll look at indexing, the query execution plans, connecting pooling and the transactions management, and also for the, longer running operations. 
 6:24: I also consider the background processing using salary so that the API does not keep the client waiting and, like, apart from the, from an, architecture perspective, I look at the horizontal scalability, load balancing, caching, monitoring, and like a proper error handling. 
 6:47: But, but nothing like, do you have like an example of maybe when you're running at scale, some problem you ran into, how did you, you know, diagnose that, like some unique situation, like a, a practical example? 
 7:03: Mhm, like I remember one example basically, like, we had a situation like where one of our healthcare record rival, APIs was started. 
 7:16: experiencing increased response time, when, multiple, departmental users was like accessing, records simultaneously, particularly when re recording records with the, the related information. 
 7:30: So initially we, suspected it, it might be an application level performance issue. 
 7:35: So, I, I started. 
 7:37: Investigating from the APL layer, I checked the application log, request processing time, and the database query execution tends to narrow down like where the bottleneck was. 
 7:48: And during the investigation, I noticed that some Django ORM queries were generating unnecessary database calls when retrieving related records. 
 8:00: we were also fetching more data than the front end actually needed, so, I, I worked on the optimizing the database access. 
 8:08: I use the link related and the fetch-related methods to, reduce the unnecessary database queries, reviewed the post-KSQL execution plans, added the, appropriate indexes, and do PT nations, so we were not returning the large data sets in like a single, API. 
 8:26: Response apart from that, I also reviewed databases connections management and, made, made sure like, we're not, holding connections longer than necessary and, after the changes we tested the APIs of the, concurrent requests and larger data, data sets, compared the response times and like verified that that results remain, consistent. 
 8:54: OK, yeah, that sounds good. 
 8:57: You mentioned in there something about a sync processing. 
 9:00: So have you done like proper async Python and you, yeah, maybe we start there. 
 9:07: Yeah, absolutely, like, talking towards the async, like, for example, like we are building, APIs that communicates with, multiple external enterprise systems, so we don't always think, like, want the applications to block while waiting for the network responses. 
 9:26: So in, in, in fast TP generally I like use async dev endpoints along with the Python, the, the Sync IO capabilities and the Asyn Con STTP clients to handle the input output bound operations and, like for example we say like suppose our. 
 9:45: I need to retrieve information from two downstream services instead of calling them sequentially and waiting for each response. 
 9:53: So we use I I guess I think I gather method to execute those independent requests concurrently and. 
 10:04: reduce the overall response time. 
 10:06: And, I've also worked with the asynchronous database access concept and understand the importance of using the compatible async, database drivers and, one important distinction is that the simply, declaring a function as async does not, automatically make it faster the operation. 
 10:27: Inside it also needs to be non-blocking like if we are calling a synchronous database driver or a like performing CPU intensive processing inside a sync endpoint, so it, it can still block the event to and for like obviously for longer running background operations I have also worked with salary workers like where we move task outside the API, like the request response cycle. 
 10:57: Sounds good. 
 10:58: Yeah, that sounds like a good deal of, I guess, one little follow up. 
 11:02: Have you dealt with web sockets and Django channels or channels in general? 
 11:06: Have you done any of that stuff? 
 11:07: yeah, yeah, absolutely. 
 11:09: WebSockets, basically in my recent project and, and one more project I've used like the, basically we say, the main difference between the. 
 11:19: Traditional re APN web sockets is that the rest follows a request, a request response model, whereas the web sockets maintain like a we can say a persistent two-way connection between the client and the server. 
 11:32: For example, I say, in an enterprise application if we want to show a real-time workflow status updates. 
 11:41: instead of like, having the front end continuously, pull the back end, so we can use Django channels with web sockets and, on the back end, we, we define web socket consumers to. 
 11:54: handle the connect connections and messages. 
 11:56: We can use the channels layers are typically backend by Reddi to communicate, between the different application instances and on the front end, VGS can establish a web software connections to, and receive the updates in real time. 
 12:12: You've done that in production, like you've used like had a web socket deployment in production. 
 12:18: Mhm, yeah, absolutely. 
 12:21: OK. 
 12:22: So, either there or just in general, like with Django, what like web servers have you used like the actual whiz gear as the like G Unicorn or Unicorn or yeah, like both, both, both are like used Gicon and Unicorn like from the Django. 
 12:40: I'm familiar with the the WSGI based development using. 
 12:45: Unicorn and basically WNGA is suitable for the traditional synchronized Django request response processing and also for the first API and like the as synchronized Django applicant, I use ASDIBS deployment. 
 13:00: The Unicon is like the ASGI server that supports the asynchronous request. 
 13:11: Sounds good, yeah, no, that's a good experience, Trying to think of which one I want to tackle first. 
 13:19: kind of this day and age, right? 
 13:20: Like AI is everywhere. 
 13:22: How do you use it? 
 13:24: Like, has it, has it, do you use it a lot? 
 13:27: Has it impacted your workflows? 
 13:29: Has it impacted anything? 
 13:31: How do you leverage it? 
 13:33: Mhm. 
 13:34: like a tool, like clot code or the LGB type. 
 13:40: Yeah, oh yeah, like, definitely, yeah, like I started, becoming a pretty important part of my development workflow. 
 13:48: Like I used tools like the clot code or the Git a copilot, like, but most recently I use Clot code. 
 13:55: Like I mainly use them for, development assistant rather than relying on them to write the entire application. 
 14:02: For example, when, when I'm working on a Django or the fast CPI project, I use clot code to, understand an existing code base, navigate through like, through, multiple files, identify dependencies and suggest improvements that, particularly, useful when joining an established project where I need to understand the architecture quickly. 
 14:26: I also use Chat and copilot for like generating the initial code debugging issues, writingpi test, unit test, reviewing the, SQL queries, exploring different, implementations and approaches. 
 14:42: Sounds good, yeah, no, that's a good fit. 
 14:45: My last main question is, yeah, how Like in all the different experience and places you've worked, what is this software development life cycle been like as a mostly like, do you try to solve everything up front, understand everything early, or do you kind of roll with changes? 
 15:11: Little bit of both. 
 15:12: How what's your, I guess, what's your experience and what's your preferred mechanism there? 
 15:17: Mhm. 
 15:18: in my experience, I generally follow an agile development approach. 
 15:22: I don't, believe in trying to solve the every possible detail upfront, especially in the larger enterprise applications where, where like requirement can evolve. 
 15:33: Like my approach is to. 
 15:36: understand the business requirement and overall the architecture first. 
 15:39: Then I, I work, with the product owner, business analysts, architects, and other developers to clarify the requirements, identify dependencies, and break the work into the smaller delivers. 
 15:51: And once we have a clear understanding, then I focus on the technical designs like if we are building a new Django API integration, if. 
 15:59: I will identify the API contract, request for response the structure, database changes and authentication requirements and error and send you. 
 16:09: after that, then we like we break the implementations into, smaller, user stories and development tasks. 
 16:16: I prefer. 
 16:18: Delivering consulting, incrementally rather than like just waiting until the entire feature is complete and during development we follow, good-based workflows, create feature branches, raised, the pull request, participate in good reviews, and write the unit and the integration test using fire test. 
 16:36: And also we involve evolve like involve the QA early like perform the integration testing and validate the functionalities against the the acceptance criteria and once everything passes, then we move to the CSCD power plants into the the appropriate environment. 
 16:56: OK, sounds good. 
 16:57: You mentioned some of the QA testing there. 
 16:59: Do you have you, do you have experience with playwright and doing, like proper, full sweep tests like that, like real user acceptance tests? 
 17:11: Yeah, like I'm familiar with the playwright and its role is like to, I've done a little bit end to end testing of the web application. 
 17:20: Not a whole lot though. 
 17:21: Not a lot of experience there. 
 17:22: Oh yeah, like just a little bit. 
 17:24: Like I understand how to playwright can be used to automate the browser, based workflows. 
 17:30: For example, in a view, view printer integration with the Jango rest, we can use Playwright to, simulate the users logging in, submitting an applications, navigating through the different screens and verifying that the expected data as displayed. 
 17:46: it also supported testing across the Chromium, Firefox, and the WebKid browser. 
 17:53: Love it, yeah, sounds good. 
 17:57: those cover like my questions, I think, mostly. 
 18:02: Did you have any, you probably got a stab at asking other guys questions when you first talked to them, but do you have any questions you have for me? 
 18:10: Mhm, yeah, like I have a couple of questions like from, your experience like working with the engineering team. 
 18:17: like recently, what are the biggest technical challenges are the team currently facing with the prosperous platform, particularly around migrating the existing functionality and integrating with the, Encompass. 
 18:32: So I haven't been too heavily involved in Encompass, like technical challenges, trying to think of like some of the major stuff, like a lot of, honestly, a lot of, a lot of what at least I'm involved in and early on in our process is not entirely technical. 
 18:54: It's working on requirements and trying to map those into our system. 
 18:58: We have a kind of a shared core of our system as well, so we have other customers. 
 19:04: Not just USDA, they use common code, a library that we developed, so kind of trying to abstract concepts so that we can have, you know, reusable workflows, reusable business logic components, whatever, that not just for one customer, so they're useful across the board as much as possible, right, like there's unique situations for everyone, but a lot, lots of. 
 19:32: Things, right? 
 19:33: Every, every one of our clients wants to do in one way, shape or form or needs to do. 
 19:39: Yeah, I think a lot, I think a lot of it, so I don't know how much they would have talked about our process and maybe, I don't know, Ron, you can probably jump in. 
 19:47: The mortgage stuff might be a little bit different than what we're doing on some of the other programs, but, I think a lot of it's. 
 19:56: Well, I was gonna say a lot of what we're doing is very rapid prototyping and get feedback. 
 20:02: So you mentioned agile, right? 
 20:03: We're almost like, right, the wording will be wrong, but like hyper agile, right? 
 20:08: It's really quick iterations of here's something, take a look at it, get some feedback, iterate on it, right, all within pretty quick cycles. 
 20:17: Yeah, yeah, and we talked a little bit about that yesterday, and you know, I, I think you kind of hit upon it too, Craig, on, you know, I think yesterday Amrit, Carl Megan was talking about the need to really collaborate and work and, and be. 
 20:34: In partnership with the other developers to Craig's point is kind of almost like shared code if you will, trying to keep our base platform, you know, consistent if you will, so that that partnership and that that communication with the other developers to make sure that you're, you know, we're not stepping on something that's gonna break something somewhere else that we didn't intend to break type of a thing. 
 20:58: And one more question is like, since you have a shared core platform serving multiple customers, so like how, how do you typically approach introducing a new customer specific functionality and do you primarily use configuration driven approaches, feature flags, or any, separate modules within the Jango application? 
 21:20: Yeah, it's probably a combination of all of it. 
 21:22: So the first one, like how do we decide, like a group will kind of talk about it. 
 21:29: Some of the leads will talk on whether, bits and pieces belong and we call it core, our core platform. 
 21:37: so we'll kind of talk about it. 
 21:39: It's often pretty obvious, like you'll take the framework enhancement bits. 
 21:44: Usually we find workflows are pretty hard to. 
 21:49: Like big complicated workflows are pretty hard to build in a way other than with tons and tons of configuration in a way that is so like flexible enough to work for all our clients. 
 22:00: So usually, like we have a workflow engine that's semi-configuration driven, Usually the bits of like actual business logic that build the workflow, those belong in the customer implementation. 
 22:16: Our architecture, like I said, it's like a shared library, but then we have like custom code that wraps that as well and can plug into that. 
 22:25: We like the core is pretty heavily configuration driven, so we. 
 22:30: We've got like part of that library is our own configuration model, with kind of like JSON JSON schemas of what config looks like and that. 
 22:40: We use a library called Constance. 
 22:42: I don't know if you're familiar with it. 
 22:44: That's basically a simple. 
 22:47: Flag-based, config system, so we do use feature flags a lot. 
 22:52: We're getting better at it. 
 22:54: Our core platform has been extracted like we had one client essentially on the government side for many years, like 3 years. 
 23:02: And now like we have more so it's been a learning experience for a lot of our developers. 
 23:08: I think everybody has kind of got their head wrapped around it now plus with the use of AI we're able to do it much easier to plug things in to like our core platform that are opt in backwards compatible, all this kind of stuff, but yeah, we use config like heavily and Constant as well, feature flags. 
 23:28: Yeah. 
 23:29: Yeah. 
 23:31: No, I don't have any questions right now. 
 23:35: OK, cool, perfect. 
 23:37: but then just to wrap up, Amri again just like yesterday, next steps are gonna be, as soon as the call is over, I'll, I'll collect Craig's feedback and then I'll go, I'll, communicate back to Sherry kind of what our decision was, and she'll, she'll reach out to you. 
 23:52: Sure, sure. 
 23:55: I appreciate you spending time with us again today. 
 23:56: Thank you. 
 23:57: Thank you. 
 23:57: Thanks, Frank. 
 23:58: Nice to meet you. 
 23:58: Yeah, see you guys. 
 24:03: I. 
