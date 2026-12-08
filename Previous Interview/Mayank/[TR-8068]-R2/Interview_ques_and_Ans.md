0:00: , am I, is it fine now? 
 0:06: Yeah, I can see you now. 
 0:08: Hi. 
 0:08: Hi, hi, how are you? 
 0:10: Good evening. 
 0:10: How are you? 
 0:11: Yeah, I did not see you for long since last week. 
 0:15: Yeah, got it. 
 0:18: OK, so let's make, you wanna be talking to CEO Craigstro, and you wanna be talking to president of the company, Superstar. 
 0:29: She's supposed to talk to you on Thursday, but she got in a meeting, so we only spoke to Thomas. 
 0:35: OK. 
 0:37: OK, yes, I talked with the, Thomas, yeah, Thomas, yeah, yeah, you spoke to Thomas. 
 0:44: Good So let's see, I just remind to. 
 1:07: And don't forget if you have some questions that we've been I discussed with you, so you can ask Craig or you can ask more on technology start and whatever it needs to be done, like, you know, a technical perspective, it's more for for Craig because he is the technical. 
 1:29: Hey, Greg. 
 1:31: Hi, good evening. 
 1:33: Hello, hello. 
 1:33: Yeah, hi. 
 1:36: Yeah, OK, so Craig, this is my aunt. 
 1:40: I'm gonna be willing you both together to talk. 
 1:44: I think she'll probably be joining a little bit later, so because I need to end off, but I think she has a doctor's appointment though, so I think she can go. 
 1:53: I think Camil knows about her doctor's appointment. 
 1:56: Yeah, she's, yes. 
 2:00: You know, so she has to leave in about 5, 10 minutes. 
 2:03: So, but I can ask you a couple of questions. 
 2:07: I can, I can so I ask you a couple of questions. 
 2:10: So, let me just ask, Yeah, what, Imagine you're just getting started and you're given a blank PC and you're given Visual Studio 2022 and you're told to to start developing a power app that needs to connect to Microsoft 365. 
 2:32: What are the first things that you would do and what are the questions you would ask? 
 2:36: OK, I understand. 
 2:37: So in this type of sector, so it's like if I'm starting with a completely new machine and I have a You can do and requirements to develop like power app that connects to Microsoft. 
 2:49: I would like to approach it in like a structured way like, I wouldn't like immediately start writing code, but I would like, I like want to understand the business requirements or like the application architecture and what like Microsoft services we actually need to integrate with. 
 3:06: So my first question, like definitely would be, what type of power apps like we are we building? 
 3:12: Is it a model-driven app or a canvas app? 
 3:15: Because The development approach is different. 
 3:18: For example, like if it's a model driven like, application, I would focus more on database tables, relationships, forms, views, or like any backend business logic. 
 3:30: And if it's it to the canvas app, I would like to focus more on the, user experience connectors and, how the app communicates with the back end. 
 3:39: And the next thing. 
 3:40: I would definitely I'm going to ask is like what exactly what I say like do we mean by connecting to Microsoft like are we integrating with SharePoint, Outlook or like Teams or or like any Microsoft inquiry for authentication that makes like I would say it makes a difference because each services has a lot of different connection and permissions requirements. 
 4:05: And once I understand that, I would start like setting up my development environment. 
 4:10: First, I would like, would make sure I have, proper access to the power platform development environment because without the access, I'm totally blocked. 
 4:18: Then I would like to set up the Visual Studio with the.NET development workload along with the required SDPS or. 
 4:25: Or like any like packages since we are working with dynamics and data work, I would install the the power platform CLI configure the authentication and connect to the development environment and definitely I will also configure the Ds and because I would want to make sure we are like following the team source control and deployment process on the video so. 
 4:48: OK, so, How would you, I'm sorry, Fred, can I leave and drop off from the meeting? 
 4:58: Thank you. 
 4:59: Good luck, my aunt. 
 5:00: Bye. 
 5:02: So how would you, begin, let's say they just wanted some hello world, just a hello world app. 
 5:10: It just shows up, How would you begin it, because my understanding is you, you begin the power app in the power up environment which is in Microsoft and Azure. 
 5:22: So how would you know you need to login and password for that. 
 5:28: Yeah, so you need the, you need the access for, for the, the, the agency, you know, they have some power app environment, yeah, so you really have to get in there and then. 
 5:40: Why do you connect that to your visual studio and then, and then what do you store and get? 
 5:46: How does that work? 
 5:48: OK, OK. 
 5:49: So if I immediately say like, the power app like itself created inside the power apps environment, not directly in Visual Studio. 
 5:58: So visual studio is mainly like used when we need to develop like custom backing components like, C blogging, custom APIs, or any.net. 
 6:07: So let's see if I'm like starting from scratch and you just want me to build a simple Hello World power app. 
 6:14: The first thing I would need is to like access to the agency Microsoft platform environment. 
 6:19: So I would ask the agency administrator to provide my organization account with the Appreciate permission is what I required. 
 6:28: Usually I would sign in using my Microsoft employee account with whatever multi-factor authentication and the agency requires. 
 6:35: And once I have those access, I would go to make.powerups.com, sign in like with my organization credentials and select the correct development environment. 
 6:45: And I would also make sure like if I'm like working in the development environment, not. 
 6:50: Directly in the production environment, then from a simple Hello World application I would create a Canvas app and I would like select the blank app, opening the Power App Studio and leave it to the screen and send its text property to Hello World and like after that I would save the application publish and then definitely tested to make sure text displayed correctly or not there. 
 7:13: OK. 
 7:15: All right, that's, that's good. 
 7:16: So then, So Then can you tell me, I'm sorry, I didn't get it that you said you'd logged into the Git to the, power apps place, but then what, what gets stored in Git? 
 7:35: sorry, I did, I didn't catch that one. 
 7:37: I, I was, what, what do you store in Azure DevOps Git root repository, I know you're doing your work locally, but how do you, you know, let's say you have 3 people developing together. 
 7:49: How can they, I guess they, they all connect to the same power apps repository, and that's fine. 
 7:54: But still, is there something that you store and get in Azure DevOps that you can do it diff, and you can see? 
 8:01: How does that work? 
 8:02: OK, OK, sure. 
 8:07: So like what I see that's like. 
 8:07: So yes, like we can store the power apps like. 
 8:10: Solution components in the and and we can track the changes and compare the versions just like we do with the traditional application development. 
 8:17: So let me give you an example. 
 8:19: Like, for example, the 3 developers working together. 
 8:22: So let's say we have 3 developers working on the same Power apps project. 
 8:27: One developer is working on the canvas app screens. 
 8:30: Another developer is like working on the data work tables and the business logic, and I'm working on the CR plugins. 
 8:37: And we like be like an integration so we would have a like a shareded of of the repository and each developer like would create their own like feature branch from the main branch. 
 8:48: Now the important part here is that we don't just like stored and be exported solutions if find good. 
 8:55: We use the power platform CLI to like unpack the solution into individual like source files which makes it possible to To the changes. 
 9:04: For example, like, for example, like for a canvas set, the sources presentation can include the screen definitions or controls and like the power and ethics formulas and for the data work we can track the table definitions and all. 
 9:18: So let's say if I modify a plug-in validation rule, I may tying in Visual Studio and come into my feature branch and create a full refresh in your debos. 
 9:29: And during that full request, the other developers can see exactly like which Cho like files I changed or which sites were added or removed and they can review my implementation before approving it. 
 9:44: OK. 
 9:47: OK. 
 9:55: So, where are you locally? 
 9:58: I'm in Liberia where do you? 
 10:01: Yeah, where do you, where do you, where do you, where are you sitting from where you'll be doing your development from? 
 10:05: OK, currently I'm in Hagerson, Maryland, Maryland, yeah. 
 10:10: Yeah, yeah, doing one master from here, yeah. 
 10:15: OK. 
 10:16: And, OK, so you'll be use the VPN to get in from there to to the, OK, to the local, OK, yeah, I think that can work, OK. 
 10:32: Now, what experience do you have with connecting, you know, creating a power app and that runs off of dynamics. 
 10:41: So we might actually have to change, I think we have to change a few fields. 
 10:46: In dynamics we're going to be adding another menu option and adding, I think 22 additional forms which would need at least 1 additional table and possibly modify another table and we talked to the agency and they said that they don't have. 
 11:06: Any managed environments right now. 
 11:08: They're only using, exchange, dynamics in an unmanaged way. 
 11:16: So what does that mean? 
 11:17: What is, so they basically, you have to copy all the changes we make, copy from our environment, copy into their environment by hand. 
 11:28: The only good news is that we're gonna be working in a different, different area that's not touching anything that they're doing. 
 11:35: So they're working in their own areas. 
 11:37: We're working in their own areas. 
 11:38: So, It's rare. 
 11:42: We should rarely find that we're changing the same table. 
 11:45: That really shouldn't happen, but in any event, we'll be doing mostly changing our own local coffee, and then at some point we'll do a, you know, we'll do a, Comparison and we can see how it now what tools have you used to make this, have you ever done anything like this before or you you usually working in a, in a managed environment or have you used a certain command, you know, there's some, there's some free tools that help that help, that help with this process. 
 12:21: Are you familiar with them XRT something something I totally understand. 
 12:26: And yeah, like I have, like, first of all, as per my experience I have worked with both manage as well and a solution chain dynamics, and I'm also familiar with scenarios where multiple development teams are working in separate environments and we need to coordinate changes before. 
 12:42: Moving them into a shared environment. 
 12:44: So in my last project as the BCommerce, I have worked on like customizing existing dynamics applications, including adding data for tables or like modifying the existing columns, creating a lot of forms and views, or like updating model driven app education. 
 13:03: So the type of changes you are describing is very familiar to me as well. 
 13:07: So now regarding that, what you mentioned about the agents using unmanaged solutions. 
 13:14: so as part of my understanding is that they are like currently, making the customizations, managing their dynamic environment rather than like, following up managed solution inloyment process, and that's like an important like distinction because like If I work on the unmanaged environment, that doesn't like necessarily mean like we have to copy everything manually. 
 13:40: We can still use the unmanaged solutions to package and like transfer our customization between the environment. 
 13:46: for example, like, let's say, we are like adding one, like one new database table or modifying an existing table or creating two forms. 
 13:55: So what I would normally do is like create a dedicated and managed solution, a particular in our development environment using our own solution publisher and the customization process. 
 14:06: Then I would add all the components we are developing to that solution, including the new people. 
 14:13: That the specific as a suitable components that we are modifying and once the development is complete, we can like export that and managed solution and import it into the that particular agency so environment that way we don't need to recreate every field form and relationships by hand. 
 14:30: So yeah. 
 14:33: OK. 
 14:36: Very good. 
 14:37: So, OK, so, Yeah. 
 14:43: Oh, I wanted to ask you, have Have you ever been, kind of leading the team in terms of, setting up every other project and like setting it up first for other people, or you're always coming into a team after everything's already completed and, and you're just, you know, helping, helping to, add additional things? 
 15:07: So one of the, one of the, I wanted to know about that because one of the unique things about this project, it's very small and you may be coming in by yourself and sort of, you know, looking at the looking at what we need and you know we have a list of people now the people are very helpful, so there's an existing team. 
 15:30: Of Per app and dynamics developers, the, the govern, they work for the government, and they're very, very helpful, and they're very knowledgeable, and they've been building these apps for years. 
 15:42: They know everything. 
 15:43: They know where everything is. 
 15:44: They set up everything for us. 
 15:46: They have all the, they can give you all the URLs and passwords and everything, right? 
 15:50: So all of this stuff is there, but There's nobody telling you what to do. 
 15:58: So you're coming in and it's like, oh, here are the requirements. 
 16:01: Here's what you have to build. 
 16:02: Here's your environment. 
 16:04: OK, and, and some people never had that situation, and so they're kind of lost. 
 16:10: They don't know how to begin. 
 16:12: So can you speak to that? 
 16:15: How would you handle this situation? 
 16:17: OK, sure, like, you are looking for someone who can come into a project, the requirement set up and start moving things forward independently. 
 16:29: And yes, like I would say I'm comfortable taking like, responsibility like in my last project I'm working as a lead dynamics and power platform developer. 
 16:39: So here my responsibility to go beyond the writing code or implementing any features. 
 16:44: I'm more, more on the hyper development side, but, whenever, anyone got like, stuck in any of the tasks, like how to start, like what to source and everything, my idea, I'm always there to like, like coordinate the development activities with other. 
 17:00: Team members as well. 
 17:01: I, I would say I have worked on both types of projects where the management environment and architecture were already established and where we need to design and build new property from the initial requirement. 
 17:13: So yeah, I'm totally comfortable with both and welfare. 
 17:23: OK, that's all the, that's all the questions I had. 
 17:27: do you have any questions from your side? 
 17:29: I would say I think I have clarified a lot of things like that. 
 17:32: I want to know like what will be the major roles and responsibilities, particular for this role for me. 
 17:40: Yeah. 
 17:41: Yeah, so it'd be working with, so we have My, my, myself as a project manager and then Adam is the subject matter expert so any questions he knows exactly what needs to be done and We already have all the PBIs in Na DevOps. 
 18:07: we're just creating sprint one right now today. 
 18:15: And so that's really it. 
 18:16: It's basically coming in and doing the development side of it and. 
 18:23: What Also, what we have is I don't know If it's possible, but so right now I'm using clouded code. 
 18:42: To develop a react application, a Python application, things like this, I've never used cloud code to develop a power app. 
 18:53: It's a very, very different kind of thing. 
 18:55: So I'm not sure, you know, how possible that is, to use cloud code for this. 
 19:02: So, we do have the all the mockups. 
 19:05: So ideally, like if I was using JavaScript, I would just say. 
 19:10: Here's the mockups. 
 19:11: We'll build a code for that, and, or at least, you know, I give it little, little tasks. 
 19:18: OK. 
 19:18: It doesn't do good. 
 19:19: The quad doesn't do well when you give it too much, but when you give it small, small tasks, it's actually quite very good at it. 
 19:26: So they give very specific tasks. 
 19:27: Here's a walkup. 
 19:28: I want you to do exactly this. 
 19:30: Here's the acceptance criteria, then you can do that pretty well. 
 19:33: I've never done this with our, so I'm not sure, but. 
 19:37: We can if this would be helpful we can set that up, in a different environment where we would do that and then the idea is that anything we develop outside because I do have cloud, I will give you a cloud, a cloud account, you know, right, to give you license, but anything we do from outside we have to bring into the, the, the, The government environment we can never ever ever ever bring anything out from the government that to the personal environment that is forbidden. 
 20:15: In fact, anyone who does that will be immediately fired, immediately, yeah, so that's like cannot, cannot do that. 
 20:22: But you can bring in code from the outside into the government environment because if you think about it, Claude doing that is. 
 20:34: When Claude builds code like that, it's not so different from I'm working on something and I copy some code from Stack Overflow, which I've done 5 million times. 
 20:44: So I to copy code from stack Overflow or I copy code from Cloud. 
 20:48: You I'm copying it into my project, never out, never out, only in. 
 20:55: So, so if that makes sense, if that's something that would be helpful, we can do that. 
 21:01: I just don't know if it can be, can be done. 
 21:05: So who does, actually I guess I should ask Claude, How it can be used for power app development, right. 
 21:17: And what, what have you done? 
 21:19: Have you done anything like this or no? 
 21:20: No, I, I, I, I didn't like directly use the. 
 21:23: I'm just making no more comfortable with the, co-pilot studio and activity stuff kind of, yeah, but for like generating any s snippets or like the Java report, the, the, the tools are very helpful. 
 21:39: So looks like what it. 
 21:43: It gave me So what is this? 
 21:52: This is, I'm not familiar with this. 
 21:54: Can you tell me what is this right here? 
 22:01: Says react plus TypeScript. 
 22:07: Our app's code app. 
 22:08: Oh, it's a code app. 
 22:10: Oh, OK, good, riding the, yeah, it's the, it's the, it's the code behind, yeah, yeah, correct, to ride the hello. 
 22:19: That's the code behind the Riley Hallowell. 
 22:24: Yeah, so. 
 22:28: And then, And then, let's see. 
 22:46: Also created. 
 22:50: A Yamo file. 
 23:00: This is OK, this is what, I see in Power App Studio open data, add data add dataverse and add the accounts and users table. 
 23:17: OK. 
 23:21: So basically you have to be, you have to be doing this on top of dynamics 365, yeah, date of birth. 
 23:27: OK, I understand, yeah. 
 23:34: Interesting. 
 23:36: So that's where we're going to be storing everything right in the date of birth in dynamic 365, yeah, yeah. 
 23:44: OK, so what kind of app is this then? 
 23:48: He said, he said there are two kinds of apps. 
 23:51: One is, one is, You said there's two kinds of power apps, yeah. 
 24:01: spell the name. 
 24:07: Yeah, oh, OK. 
 24:09: We can have any more apps, and modern apps. 
 24:14: Yeah, yeah. 
 24:17: So, Can you tell just from this which one this is or no? 
 24:24: Mhm. 
 24:26: Apart from this. 
 24:29: This one could be either one. 
 24:32: Yeah, yeah, let me check. 
 24:33: Yeah. 
 24:36: I think like from what like you are showing I can identify this is a canvas power app connected to the Microsoft data was and the main indications are that we are defining the screen we are using IML yeah, correct. 
 24:53: OK. 
 24:54: Yeah. 
 24:57: What would be the other way of doing it? 
 25:00: Model driven. 
 25:00: What does that work? 
 25:01: How does that work? 
 25:03: We can, we can just like, go in the, in the data environment and we can just like, create one of the more one app and we can just add all the required tables, entities, or like any cloud flows in the site maps. 
 25:17: And we can just play with, play with them, play with them like reading the forms views particular and that and then that entity and we can attach that entity to the site map and just yeah we can like play it with the with the like the model even app so yeah. 
 25:35: But, so then how does that get connected to, to, the dynamics then? 
 25:41: OK, so how the moral one, OK, so basically we are just like, if, if we are like going to like, in the, moral driven app is basically that is like directly built, on the top of the data person so which is also the what I think, underlying data platform for dynamics. 
 26:00: We don't like directly need to build the entire user interface from scratch. 
 26:04: We configure the, as I mentioned earlier, the data stables, relationships, forms and views, and then add those components to the modern app to the app designer. 
 26:14: So yeah, that's all. 
 26:19: With the app designer, but then, but then how does it, how does it eventually store the information in back into Back into dynamics, like how does that, how does that work? 
 26:30: So I guess, I guess what you're saying with, with Canvas. 
 26:34: The tables already have to exist and then you build on top of it, or, or is the model driven that it's you, which one you start from the database and one you start from the other way, right? 
 26:43: Something like that. 
 26:44: OK, how does it work? 
 26:45: OK, so the main difference is like where we start designing the application, but both canvass app and model driven apps can use the same database database. 
 26:54: With a model-driven app, we generally start with the data model. 
 26:57: So first we create. 
 26:58: Create or identify the data tables, define the columns and relationships, and then configure forms and views on top of those tables. 
 27:06: For example, let's say we create a reservations table in data one. 
 27:10: So we define fields like shelter, bed, or like status. 
 27:14: Then we create a model driven app and then add that table to the application. 
 27:19: Now whenever a user opens this like. 
 27:22: Reservation form or enters any information and click save. 
 27:26: The model driven app automatically saves that record into the data, or reservation table. 
 27:31: We don't need to write a separate API just for basic create rate update or deletion records. 
 27:37: And within our camera set we usually start by designing the user interface like screens, buttons or any drop down something like that. 
 27:45: So yeah, OK. 
 27:48: But with canvas, you don't start with a model. 
 27:51: Huh, what? 
 27:53: With Canvas site, so model driven, you start with the model. 
 27:56: Canvas, you do not start with the model, yeah, yeah, basically we typically start with the user interface rather than the data model. 
 28:05: Yeah, OK, OK, OK, I see, I see. 
 28:06: Start with the user interface. 
 28:08: Can you use the designer also? 
 28:09: Yes, yes, definitely, yeah, we are we are definitely designing it, yeah. 
 28:16: OK, yeah, I guess that's probably how we would go this time. 
 28:19: With the with the designer, OK. 
 28:25: Alright, yeah, I guess that's what we need to get started. 
 28:29: So, OK, good, good. 
 28:31: So, what is your, availability to start? 
 28:35: Yeah, so I'm just the immediate joiner as I have like, my content is already ended with the com, so I have like immediate joiners, yeah. 
 28:43: OK, OK. 
 28:46: OK. 
 28:50: Very good, yeah, because we're just, we finished all the requirements we're about to get them. 
 28:59: we're about to get them approved. 
 29:01: We got a few of them approved. 
 29:02: We're about to get the rest approved. 
 29:04: So the time to start development is definitely now, And We have only 100 user stories so far. 
 29:17: Probably there'll be some more. 
 29:18: Some things need to be split, that kind of stuff, but it's not, it's not, it's not really huge, so it shouldn't be too bad. 
 29:29: it should be a nice, a nice little, nice little app to build. 
 29:34: the one thing they have not done at the agency, they've never done an external ad. 
 29:40: All of their ads. 
 29:43: So we have to figure out how do we make this app available to the outside world. 
 29:48: Mhm. 
 29:49: So I can use it on my phone from anywhere that's that we haven't done yet, so that may take some time to figure that out. 
 29:56: Yeah, OK, so we haven't figured that out yet, so we'll be working with the security team to see how we can do that. 
 30:02: OK, sure. 
 30:04: Because the vast majority of power apps are always internal, right? 
 30:07: Nobody's creating a, a power app, you know, for, for iPhone, right? 
 30:13: If you create, if you're creating an iPhone app, you created in Swift or you created in something else, you don't really, you don't usually create it, power apps, but for them it makes sense because they already have. 
 30:24: Probably 30 different flower apps. 
 30:28: So they know how to build apps very well, so they want us to build another power so they can maintain it nicely because they have all the people that know that. 
 30:35: Got it. 
 30:36: So that's why to do that, yeah. 
 30:38: So, OK, alright, well thank you very much for your time. 
 30:43: OK, before wrapping up, like, I have one more question like, what will be the next step from here? 
 30:48: Is there any further down or something? 
 30:52: yes, I think you may have one more quick interview maybe, with the, with the president of the company and then that would be, yeah, OK, sure, sure, yeah, yeah, that's all I have. 
 31:04: Yeah, if you think if you say everything that you said to me, you'll be, you'll be in good shape, yeah, yeah, yeah. 
 31:11: Alright, sir, good to talk to you. 
 31:13: Thank you. 
 31:14: bye bye bye bye. 
 31:20: You know. 
