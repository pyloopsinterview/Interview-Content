0:00: About yourself, your current text stack, I think I'm able to see your profile. 
 0:04: Quite interesting, lots, lots of technologies, right? 
 0:07: So if you can just give me a quick introduction, with the profile would be really great. 
 0:11: Yeah, sure. 
 0:12: so like, as you know, like my name is Liva, and like I have over 10 years' experience in software development, mainly like focusing on Python backend development and API development and, you know, like, enterprise applications. 
 0:25: And like currently, I was working with Cumberland Pharmaceuticals as a lead Python developer where like my main responsibilities, you know, that were including building Python-based services, developing, you know, the APIs. 
 0:37: Or like, you know, something like working with SQL databases and in like integrating systems, different systems. 
 0:44: And like in terms of my tech stack, like Python is my primary language and like I also work with SQL, Django, Flask, fast API and no JS and on the cloud and the website, like I'm familiar with AWS Docker Kn it is and obviously like CSCD pipelines and like infrastructure automation using some tools like Dara home. 
 1:06: And like I, I have also worked in enterprise environments across like healthcare, banking, aviation domains, and retail. 
 1:14: And like recently, I have been particularly interested in distributed systems and something like a cloud native architecture and using, you know, like AI assisted development tools to like particularly improve productivity while, you know, like maintaining code quality and security. 
 1:30: So yeah, like overall, what I what I say I I like these are all all about me. 
 1:36: OK, good, thank you very much, Diva. 
 1:38: This is really good, right? 
 1:39: Thanks a lot for, giving me the details. 
 1:41: So you talked about distributed, publication architecture, distributed systems, right, as well as cloud native applications. 
 1:47: So do you have any experience in the past? 
 1:49: have you worked on how to design a distributed architecture, distributed components? 
 1:55: anything, do you, do you have any, any experience with that in the past? 
 1:58: Yeah, like, as I said, like I, I do have experience over there, like in, in my recent project with Cumberland Pharmaceuticals, like I worked on back end services and, integrations where like you know different applications need to, exchange data like reliably. 
 2:13: And that actually gave me technical experience with some of the key principles of, like, you know, distributed system design. 
 2:21: let me give you an example. 
 2:23: imagine like we have one internal application that sends a pharmaceutical operation records, to, to another system. 
 2:31: Then in that case, like I would design a Python-based API to, you know, validate the incoming data, process it further, and like. 
 2:39: Finally stored it in our database and like I, I would also include like proper timeouts, error handling, structured logging, and at the same time, you know, the most important real-time mechanism for temporary failures and yeah, like from an architectural approach, like I, I usually prefer keeping services like loosely coupled so you know that a failure in one component does not actually bring down the entire workflow. 
 3:06: And for, for, for what like forey processing, depending on the requirements, like I would consider services like like Amazon SQS or something like a Kafka. 
 3:18: And like last but not the least for the like deployment side, like I would look something like a docker and govern it is along with AWS monitoring and like building and like monitoring CCD pipeline. 
 3:30: So yeah, I would say yeah. 
 3:32: OK, got you, got you. 
 3:34: Thank you very much for that. 
 3:35: Yeah, so, so coming back to your primary programming language, right, you are having experience with Python. 
 3:40: do you also have experience with any other programming languages like.NET or Java, Wlang? 
 3:46: I think I saw that G language is also there in your resume. 
 3:49: Yeah, yeah, like I have so. 
 3:53: So do you also have any specific experience on.NET technology as well, or like your Python and Glang only, right? 
 3:58: No experience on.NET, like, like I, I, I know the overall of Do.NET, but like I, I have exposure of Go go like something for a backend development, regarding Do.net. 
 4:09: I have not worked extensively within my project, but like, obviously like I have knowledge regarding that. 
 4:14: I have worked in my, in like my personal project, so yeah. 
 4:19: Got you. 
 4:19: Got you. 
 4:20: OK, so primarily I think you are a Python developer, right? 
 4:22: So within Python, right, generally I've seen your previous project mainly into Python programming. 
 4:27: So what kind of backend component you have designed so far, right? 
 4:31: do you, do you design any component which is mainly into messaging driven or asynchronous communication between client and server, right? 
 4:38: Or maybe even driven is basically other model, right? 
 4:40: So do you have any hands-on experience with that? 
 4:42: yeah, yeah, like Python, obviously like it is my, one of the primary languages, and Like if I, if I come to your question, like I, I work mainly on Python backend services and EPay integrations, and you know, like I understand how asynchronous and even driven communication helps, you know, like, when an application needs to handle multiple operations efficiently. 
 5:06: for example, like in, in, in, and then like enterprise workflow when an API receives, let's say a business record and like then we can validate the request synchronously and like, you know, then move, move longer running processing into, something like a background task. 
 5:23: So like in that way the client gets a response quickly instead of, you know, like waiting for the entire workflow to finish. 
 5:29: And in Python, like I would consider asynchronous for programming with with something like async IO or fast API, async in points, when, when the workload involves like IO operations, such as like calling external APIs or let's say like accessing accessing other services. 
 5:47: So yeah, like, and, and one point that I also want to go like for decouple processing like a massage worker such as like Kafka or Or like AWS SQS can allow, you know, one service to publish an event, while, while another service processes it like independently. 
 6:05: OK, OK, got you. 
 6:06: So when you're implementing these components, right, do you follow any specific methodology, to break, this, into, let's say, domain-driven design could be one of them, right, which will be able to help you to break your systems and actors, right? 
 6:19: What kind of those boundaries we have, what is the scope, right? 
 6:22: And then you should be able to design like each and every, each and every use case of the component, right? 
 6:27: So do you have any hands on experience working on design methodology called DDD, which is like a domain-driven design. 
 6:35: yeah, like, particularly on DDT, like I understand the core principles of, like, a DDD, like, you know, domain design division, and like I try to apply similar, similar ideas when, you know, structuring back in the applications, especially like when, when the business logic become more complex, for example, like, you know, I, I would first understand the business processes with like stakeholders and, like I would say, I, I would say, you know, like, I identify the main domain concepts such as like, operational reports, validation, rules, and like processing status, and at the same time, like I would separate responsibilities into logical components rather than I would say putting everything into, one large like Python service and I can use concepts like bounded context to like, you know, define clear boundaries between different, different like business capabilities. 
 7:30: So, if two domains need to communicate. 
 7:34: At that time, like I would define clear ABI contracts or use or use like e-synchronous messaging when appropriate, and I would, I would also avoid sharing, you know, you know, like something like an internal database models directly across, service boundaries. 
 7:47: So yeah, like my experience is a stronger in. 
 7:50: So do you, so do you follow any specific design patterns and principles while designing the components? 
 7:55: So let's say you got a specific requirement, right? 
 7:57: So what kind of, Consideration, right? 
 7:59: You do from a design patterns and principle perspective. 
 8:02: can you just mind if you can just tell me one or two scenarios which you have handled in the past and you feel is that OK, that particular design pattern is the right, right, solution to solve that particular problem, right? 
 8:13: Yeah, yeah, like one of the most common like. 
 8:17: Design principles that we use is a solid principle. 
 8:19: Obviously we use design patterns based on problem. 
 8:22: I'm talking, I'm talking about, no, I'm not talking about the solid principles, right? 
 8:25: So I'm, I'm talking more about microservices and distributed, yeah, the distributed architecture perspective, right? 
 8:31: So let's say how you handle the transactions, right? 
 8:33: Do you have any specific methodology to handle the transactions in Python applications? 
 8:38: So how you handle the transactions today? 
 8:41: Mhm, mhm. 
 8:41: OK, so yeah, like, like in Python applications I generally handle our database transactions using like, transaction boundaries, making sure like that a group of related operations, either complete successfully or, you know, rolls back if something fails. 
 8:57: So suppose like we need to validate an incoming record, and like insert it into a main table and update its processing status in like something like another table. 
 9:08: So like I would wrap. 
 9:11: like those database operations in a single transaction, and if any operation fails, I would roll back the transaction, you know, like to avoid leaving the, database in an inconsistent state. 
 9:22: Like I use something like a SQL alchemy, that I can use, session transaction context and with, with Django like I can use, something like an atomic function, you know, so yeah, yeah, I'm, I'm like last for like distributed workflows like it's a little different. 
 9:38: Because, like, you know, our database transaction cannot like usually cover multiple independent services. 
 9:43: So like in that situation, I how you differentiate, so how you differentiate global transaction versus local transaction? 
 9:50: And did you get a chance, any use case where you are dealing with the distributed transaction which is mainly global in nature. 
 9:55: Right global transaction where let's say you have some third party system they're also interacting with your application and they're trying to modify the behavior of your data and behavior of API, right? 
 10:04: How you basically consume today. 
 10:06: So can you just talk to me about an example of a global transactions, how you do that today? 
 10:10: Sure, sure. 
 10:10: So like for global transactions, like, like the way I look at it is something like a local transaction happens within a single database or a or a transaction resource. 
 10:21: Whereas like like global transaction involves multiple independent systems that you know like that you need to coordinate to a to complete a business operation, for example, like imagine like our our application receives an operational record, that saves it in our database and you know then like further sends that information to a like a third party system for further processing. 
 10:45: So like the database update is a local transaction, but, but at the same time like coordinating our database update with a third party system that actually becomes a distributed transaction problem. 
 10:57: So yeah, like in that situation I would not assume both systems can commit or roll back together. 
 11:04: Instead, like, what I can do is like I would consider a saga pattern, something, something like a saga pattern that I can do, and we could, we could, we could like we could save the record locally and publish an event for reliable messaging mechanism or such as SQS. 
 11:19: So yeah, like I would, I would also use something like an item important keys or item important cities and coalition IDs for like, yeah, that would be my approach. 
 11:31: OK, OK, got you, got you. 
 11:33: So let's say I'm having one scenario and probably I wanted to deep dive with you in the particular scenario, right? 
 11:38: So, very recently I have implemented 1111 web application come mobile application because it was able to load in any kind of interface, right? 
 11:49: So, and I'm basically, like, like, like. 
 11:51: Like, like dealing very much into organic products, right, and I'm distributing across, multiple societies, multiple peoples, and all, right, so what is happening is that as soon as I, as soon as I basically, upload the new inventory of, the, the items right in my, my, my application within, within 1 day or within like you can say 12 hours or 14 hours, right, my, my inventory goes out of the stock, right, because first of all it's organic in nature and, and. 
 12:20: I, I, I think it is best of market price, right, and people are basically like, like the product, so they basically want to, so, so what happens is that there are some of the customers, they basically not able to buy the products and when they come and then see that the product is already out of stock, right? 
 12:34: So, so, so I wanted to enable one functionality called notify me, where you will be already having customer's mobile number and email address, and I would like you to be. 
 12:44: trigger a message or maybe email or push notification where you should be able to notify the customer, specifically those customers. 
 12:51: They basically came and click the button for notifying me. 
 12:54: So as soon as you have the new inventory, like uploaded into your system, right? 
 12:59: So let's say there is an inventory service, right, and there will be a notifying me service. 
 13:03: There is a notification service for notify me, right? 
 13:05: And when you click notify, then you should be able to go back and then. 
 13:09: Put a flag against that particular customer who basically asked which your product to notify me, right? 
 13:14: So let's say you have 100 of products in your, your site, right, but only one product he, he wants you to notify and maybe there is also an option where he can, you know, he, he wanted to buy multiple products from your side, right? 
 13:25: And for those also, so you should be having some kind of, like a two dimension metric about product and which particular product is out of stock, which he's interested. 
 13:33: To buy, right, and I want to basically have a notification service, right? 
 13:37: So I don't want you to implement an inventory service. 
 13:39: So just assume that you have a service where whenever any new buyer comes, right, to products, organic products, you could be asking them, give me your mobile number, your name, your email address, right, pin code, all those information. 
 13:51: So that's a registration service which is already implemented, right? 
 13:54: So it's pretty much like a multiple services microservice, right. 
 13:58: The second one will be inventory services. 
 14:00: So as soon as you upload the inventory services, you're notified services will come to know some kind of intelligence. 
 14:05: Is that OK, there is inventory available right now. 
 14:07: So I don't want you to implement inventory service. 
 14:09: You can just consume that inventory service, and then you can get that information, and you can start sending a notification to those users. 
 14:16: They've already subscribed, right? 
 14:18: Like, let me know once this particular product is back to the stock, right? 
 14:21: So if you have to implement like this kind of services, right, what kind of implementation you can do and specifically how you can handle that saga. 
 14:28: How you can handle the transactions between the services, right, and then how you should be able to allow the customers to buy the specific product which is available back to them. 
 14:37: Any question you can ask me, yeah. 
 14:40: yeah, that's a pretty long question I would say. 
 14:42: OK, so, so like if, if, like we have multiple things do we like we have to flag an issue, we do not have to like, like actually create an inventory. 
 14:51: Instead we have to consume it. 
 14:57: Yeah, yeah, like the way I think of this is like, you know, I think the requirements are clear, but, but I would design this as an even driven Microsoft's architecture. 
 15:08: We're like the notify like the specific service you said like notifying you, isn't it? 
 15:14: Yeah, so like the notifying me service manages, you know, customer subscriptions and, you know, like notification service, you know, that that particularly handles email or something like a SMS or a push notifications. 
 15:27: And first, when a customer clicks notify me for a particular product, I will store a subscription against the customer ID. 
 15:36: And, and we can have a like product ID also so like that actually gives us a many to many relationship because you know like one customer can subscribe to multiple products and, and, and like you know one product can have many, many like many interested customers so when When, when, when like the inventory service receives a new stock, it publishes an event actually, let's say like event is like inventory stock or something else, so you know that containing the product ID and like available quantity. 
 16:09: So like I would consume that event through SQS or something like an event event mechanism, yeah, Kafka, and like then query the subscription for that product and into the notification request and Coming to the transaction reliably, you know. 
 16:27: To make the transaction reliable, like I would use the transaction outbox, like outbox pattern. 
 16:31: So, like the subscription updates and like, I was like even publishing don't get out of sync and for failures across services like I use. 
 16:41: A retrain mechanism and something like I can remember like we can use a dead letter QQ. 
 16:48: And a saga would be useful if like the overall flow, you know, that requires compensating, business actions, but at the same time like I wouldn't introduce one, just for sending notifications. 
 17:00: So yeah, like this is the way that I can think and like yeah, like I will track the notification status at the same time and report, you know, like, avoid repeatedly notifying the same customer for like same, same, same, same restock even so yeah. 
0:00: At the same time and report, you know, like, avoid repeatedly notifying the same customer for like same, same, same, same restock even so yeah. 
 0:09: That would be my important. 
 0:12: So what are the challenges here in this particular cases, right? 
 0:15: where exactly you see is the most challenging things you have to face and to have this kind of requirement? 
 0:19: , the most challenging thing in this particular scenario would be, I like One thing, one thing I would say like handling a large number of notifications at a particular amount of time. 
 0:34: I, yeah, like imagine if we have a popular organic product that comes back in, like comes back in stock and thousands of customers have, actually subscribed to it. 
 0:43: So like I would not send all the notifications directly from that particular inventory service. 
 0:48: Instead I can use, like, as I said, like I can, we can use SQS, for, you know, like to cross notifications asynchronously and, like, yeah, so, so let's say, let's say the challenge, the challenge, the biggest challenge what I see is that, OK, how do you To know that, the inventory services know having having stock or doesn't have any stock, right? 
 1:10: How you can build that intelligence, right, or how you can build the detection part is it OK whether the product is back to stock or product product is out of stock, right? 
 1:18: How you can build that because you know every service is basically stateless, right? 
 1:21: It doesn't. 
 1:21: To know what exactly is changing the inventory service, right? 
 1:24: So you have to do some kind of interaction between your service, right? 
 1:27: So let's say you're writing a new service called notification service. 
 1:29: Notification service can call inventory service, and it will be a synchronous communication between both of them, right? 
 1:34: And as soon as inventory will have any, any change, right, you should be able to get. 
 1:39: first of all, your service notification service will get a trigger. 
 1:42: Is it an event that, OK, now, I think I have some material handy with me. 
 1:46: And then your notification service will have intelligence to identify, OK, whom I have to send this notification, right? 
 1:51: So how you can solve these two problems specifically? 
 1:53: Can you tell me first of all how you detect when the product is back to the inventory, like for detection when the product is back to the inventory, like I can detect it. 
 2:03: I, I can like I can detect it. 
 2:06: Like Like I would like I would establish an event driven integration, particularly where the inventory service updates of products quantity or like it publishes an event containing the product ID or previous stock state or the new stock estate or something like an event ID. 
 2:24: So yeah, like you know, like I, I, I would not rely on the notification service continuously calling the event service because you know like that. 
 2:33: In my opinion, that actually creates unnecessary traffic and delays detecting like detecting the stop changes. 
 2:40: So yeah, like, let me give an example. 
 2:42: Like if, if we have an organic, if organic apples go from something like let's say 0 units to 100 units, so like at that time the inventory service publishes a particular event. 
 2:55: Let's say it publishes inventoryo event like as I discussed earlier, so like our notification service consumes that event through STS or Kafka and then identifies the transition from, you know, like, out from stock to to in the stock, like, you know, from that stock to in stock. 
 3:14: And if the inventory service does not support the events, then in that case, like I would consider following its API periodically, as, as a, as a feedback comparing the latest stock state with with, with like previously stored state. 
 3:29: So yeah, like, and one thing that I can also do is like I would also make even processing item potent. 
 3:34: So, you know, like. 
 3:36: this is, this is something like pretty important. 
 3:38: Like we don't want a duplicate events, you know, to trigger duplicate notifications. 
 3:43: So yeah, like the key is that. 
 3:46: Inventory inventory service owns the stock information while while the notification service, you know, that maintains the subscription data and like reacts to what like something like a stock stock change events so that actually keeps the service loosely coupled and like makes the solution easier to scale so yeah. 
 4:08: OK, OK, so, so from a, from a, from a microservices interaction perspective, right, what kind of design pattern you can use, right, so that whenever the inventory updates, you will be also getting updated, right? 
 4:19: And then you can start triggering a notification. 
 4:22: So my, my questions are how you can build that intelligence, right? 
 4:25: Is that OK? 
 4:26: once the inventory is updated, so now you detected, now you know that, OK, there is a changes. 
 4:30: So I believe it was 0, now 10, and from 10 it become 100, right. 
 4:35: And then how you can start, start triggering the notification. 
 4:37: What is the trigger, right? 
 4:39: Do you have any kind of events which you can trigger and you say, is that OK, when this happened, and this should happen, right? 
 4:44: So how that like everything will be events here, right? 
 4:48: So one event triggered to other event, other event triggered to another event, right? 
 4:51: So how you're going to design this, the the flow workflow of the entire events and how it is going to solve this kind of problems. 
 4:59: like, exactly, exactly, like I got it. 
 5:01: I got it. 
 5:01: Like I would use something like a publish, like publish subscribe title, with event even architecture, and the important part is that, you know, the inventory service needs to publish an event, whenever, whenever the stock changes. 
 5:14: So again, like the example that I gave you, so the notification service that subscribe to an event through SQS or like a car for consumer and Let's say like if if 5000 customers subscribe to you like organic apple, the services types do suspicion and like creates notifications and messages for them. 
 5:34: So a separate worker then send emails or SMS messages or yeah, push notifications and To, to like detect the actual stock transition, like the inventor service would, like, you know, own the logic because, you know, it, it knows the previous and current quantities and it publishes a restock event when like the quantity changes from zero to a positive value. 
 5:58: And like I can also use like I can also use an event IDs like you know, a retries and a data a queue to handle duplicate events and failures. 
 6:08: So yeah, like this way download data rating service reacts to like stock changes. 
 6:14: So will you be able to give me some sample code again? 
 6:16: I'm not looking at the entire application to be implemented, but let's say between inventory service, right? 
 6:20: You have a service called inventory service, and we have a service called, notify notification service, right? 
 6:26: And notification service has to pop the inventory service, and the trigger should be coming like probably subscribe, right, using Kafka, as you mentioned, right? 
 6:33: So what you write in inside Kafka listener, Kafka, consumer, producer, if you can just tell me. 
 6:39: Some piece of code will be really great in the screen share so that I can understand like how you do today, right? 
 6:44: OK, so like do I need to like write the code or like yeah, I think if you can give me again, I'm, I'm not asking you to fit entire application. 
 6:51: I know it takes time, but what I'm saying is that, OK, how eventually it works between the components, right? 
 6:56: So let's say there are two components, right? 
 6:57: I told you, right, one component is basically your, inventory service. 
 7:01: So inventory service is basically here. 
 7:03: It is basically. 
 7:05: Producing, right, you're not the services consumer, right? 
 7:08: So, so between these two services, how the exchange data exchange is happening? 
 7:11: What is the trigger? 
 7:12: What is the event is happening? 
 7:13: If you can at least tell me something about that would be really great. 
 7:16: Yeah, sure, sure. 
 7:17: So like, do I need to share the screen first? 
 7:20: Yeah, yeah, you can, you can, you can, there is a button called share screen, the 4th option below, and then just click that and you can use notepad or any online editor, whatever you're comfortable with. 
 7:40: is it visible like to you? 
 7:42: Yes, yes, please. 
 7:44: Yeah. 
 8:01: Oh, they're saying I have to add a question. 
 8:05: And then I have added a question in the chat window, right? 
 8:09: One minute now I'm just adding a question to there so that. 
 8:25: Yeah. 
 8:26: Yeah, yeah, I got it. 
 8:30: I hope you are able to see now. 
 8:31: Yeah, yeah, yeah, I can see. 
 8:32: I'm selecting a language called Python. 
 8:36: A, Python 3. 
 8:38: OK, sure. 
 8:52: So again this is like a just a use case for you, the actual use case, the other line which I've given you, right, if you can go back and copy that as well. 
 8:58: So basically I'm asking about, the, the interaction between detection between notification service versus inventory service, right? 
 9:05: And assume that notification services are already there with you today. 
 9:08: And then you also have inventory services implemented by some other developer in the. 
 9:12: Team, right, so, so, no, no notification service you have to write something so that you know how the detections are happening, how the notification service is calling the inventory service and saying is that, yeah, I think now inventory is available. 
 9:24: That kind of answers is coming to you, right? 
 9:26: And then you can that trigger, notifications to the users they have subscribed for the product, product to buy. 
 9:33: OK. 
 9:35: Oh I go to it. 
 10:00: like the first thing. 
 10:06: The first thing I'd clarify with the inventor service. 
 10:10: It's it's like how, like how inventory changes are exposed. 
 10:16: Exactly. 
 10:18: So inventory, so let's say inventory is another service, right, other microservice, and inventory service will have its own small schema database, right? 
 10:25: And inventory schema will be like an inventory ID, inventory item name, cost, any discount, right? 
 10:32: So those kind of information will be stored in, so it's a couple of type tables, and these tables will be, basically talking to your inventory service, right? 
 10:40: And I'm having one, I'm having one admin interface where I will be able to. 
 10:44: Upload the inventory. 
 10:45: I'm just giving you the background, right, how it works, right? 
 10:47: So I'm, I'm like an admin. 
 10:48: I'm like a, I'm like a site administrator, and I will come and say, is that, OK, now I'm having this XYZ mango, which is organic mango, and now came back to, so I think 50 kg is basically as inventory back, and I can quickly go back and as admin. 
 11:02: I can, so, so like I'm a store manager who's the admin who can basically see in the stock what kind of item came today in the morning, fresh items, and I can quickly go back and. 
 11:11: Upload so from my admin portal I can upload and as soon as I upload the, the inventory service will have its own database schema, a relational schema. 
 11:18: It will be able to update the inventory against each and every, each and every item. 
 11:22: So that is like that is the inventory services which I have designed in the past. 
 11:25: OK, yeah, yeah. 
 11:27: Let me, let me do it. 
 11:28: Let me. 
 11:29: Yeah, yeah, sure. 
 12:28: You know, like I'm creating a method. 
 12:31: This like function actually accepts two parameters. 
 12:35: Of previous stock and currency. 
 12:38: Mhm. 
 12:42: So like, you know, this, the purpose of this like is to detect whether the product has, you know, like, came back or in stock, gone out of stock or like that remained in the same stock status. 
 12:58: yeah. 
 12:59: Styling conditions to validate the stock quantities. 
 13:31: Here, like, you know, involuntary quantity should not be negative in this example. 
 13:36: If if either like either it's quantity is negative, so stops at 0, right? 
 13:42: So let's say there is the last product is available and somebody buys out the product, it said it becomes 0. 
 13:46: As soon as it becomes 0, you can, you can, you can stop the optimal buy and instead of buy button next to the buy button, there is a button called notify me activated. 
 13:55: So buy will be disabled automatically when it becomes 0. 
 13:58: It is also implemented. 
 13:59: That is implemented by us, right? 
 14:01: So as soon as that product inventory becomes zero, right, then you can disable the buy option button, right? 
 14:07: Disable in the sense nobody can that button, right? 
 14:09: And next to that you can enable another button called notify me. 
 14:13: So notify me button can only be visible to the to the users when it becomes zero and there's no minus negative activity, yeah. 
 16:31: Like I have added this LF condition, like, you know, that detects the opposite, like opposite transition. 
 16:37: the product like available in stock, but its quantity has not reached zero as I said. 
 16:43: So OK, so I'm able to see only the, the, your screen where you have given pasted this, this notify me requirement, but if you're typing something, I'm not able to follow that actually. 
 16:56: I don't know where exactly you're typing. 
 16:58: Oh, like, like the screen is visible to you. 
 17:02: Yeah. 
0:00: Queen Elizabeth Yeah, the screen is as well to me. 
 0:04: So I'm having, this screen where you have, you pasted this requirement, right? 
 0:09: Or like I'm writing the code and. 
 0:12: I don't know Yeah. 
 0:14: OK, sure. 
 0:15: Yeah, continue, please, yeah. 
 0:18: Yeah, I wanted to see it. 
 0:19: Yeah, yeah, I wanted to see it. 
 0:21: Yeah, that's correct. 
 0:32: So when you call from one service to another service, do you follow any template, any pattern? 
 0:37: You, how, how basically in Python you can talk to two different API synchronously or as synchronously, like. 
 0:45: For like for like asynchronously, I would say, you know, I generally choose between asynchronous synch communication based on the business requirement for like synchronous communication, I typically use the request library or or or like STTP client like STTP X. 
 1:02: And yeah, like for asynchronous communication I can use something like an STTPS async line with Python's Ayn dial. 
 1:11: So yeah, that's all. 
 1:15: Mhm. 
 1:17: So how do you handle the response, right? 
 1:20: say that API is giving you the response, right? 
 1:22: And the API is giving the response. 
 1:24: So how do you handle the response? 
 1:28: like for handling the response. 
 1:31: see, like, like, I usually handle API response by checking the SCDP status code first. 
 1:36: that is the foremost thing that I would do and like validating the response data and like then handling errors appropriately. 
 1:43: For example, like here in our inventory scenario, like suppose the checkout service calls, something like inventory API. 
 1:51: Do you know, like, actually check whether organic mangoes are available or not. 
 1:55: So, yeah, like, like, in this example, like, you know, I would use, structured logging and correlation ID for troubleshooting and then like apply retries with back off. 
 2:11: Mhm. 
 2:18: Do you also see any design pattern you can use over here when you are talking to two different API and some exchange are happening between that? 
 2:26: So any, any design pattern you can implement here, like in this scenario like the design for the next few years, yeah, definitely like, we are communicating to do, I think the adapter pattern is something that I can use here. 
 2:43: I'm talking about the microservices, distributed, design pattern, not like a core core, like design patterns, right? 
 2:50: Oh, so like microsource design pattern. 
 2:53: Yeah, yeah, yeah, how, because you know these are not distributed systems, right? 
 2:55: There are multiple systems talking to each other. 
 2:58: So when, when, when you have a distributed or remote connection in between, what kind of design patterns you can use? 
 3:03: Yeah, I can use a saga pattern or something like a transaction outbox pattern at the same time. 
 3:09: They're not doing transaction, right? 
 3:10: So basically you're just calling the service and the service is giving you the response, right? 
 3:14: You're not committing anything. 
 3:15: You're not asking notification service to update any information back to your, inventory service, right? 
 3:20: I'm not updating. 
 3:20: I'm just asking, give me that whether you have inventory available or not, right? 
 3:23: You just respond, Yes, I'm having 10 inventory available for XYZ product, right? 
 3:28: So you give me the response. 
 3:29: Come back in JSL format and I can update and start sending notification, right? 
 3:33: So I'm not updating your data, right? 
 3:34: So unless I'm not committing anything in your database table, I'm not modifying the current data structure of your inventory services. 
 3:40: That is not a transaction here, right? 
 3:41: And your inventory service is not doing any kind of data update to your notification service, right? 
 3:45: So nobody's writing anything here, right. 
 3:49: Like if I'm It's just like a communication and you call that service. 
 3:53: Let's say you call me and you ask me, OK, have you done this? 
 3:56: I said, Yeah, I've done it, right? 
 3:57: That's it. 
 3:57: That's it you need from me, right? 
 3:59: So it's like a just a, like a just a communication between two. 
 4:02: It's like a handshaking, right? 
 4:04: And when, when we're doing hand checking, then I'm giving up a task one or so and so I've completed. 
 4:09: I've checked in my code in life, right? 
 4:09: That's a status of it, right? 
 4:11: Something similar here, right? 
 4:13: So here two services are just talking to each other and they're just passing information. 
 4:16: Is that OK? 
 4:17: Yeah, I think I got the 1010 inventory for XYZ mango, and, this is the price, right? 
 4:22: And then you start sending a notification to the user. 
 4:24: They subscribe or they want this particular product, right? 
 4:27: They're interested to buy this product. 
 4:30: yeah, yeah, like, like, yeah, go ahead. 
 4:32: Reading data from another service that like that actually not require a distributor transaction and if I am writing a subscription that like that's that's a local transaction in the notification service or not the inventory service yeah like so for for like for your you read only EPI interaction like I would focus on EPI composition or timeouts and time like error handling and possibly by circuit breaker pattern. 
 5:54: Any other other design pattern do you think of can be applicable over here designing such kind of system? 
 6:00: I think you talk about producer consumer is also another design pattern, right? 
 6:03: I don't know event sourcing. 
 6:06: Oh, sorry, like, like your voice couldn't. 
 6:10: I think you're talking on mute that we're not able to hear you now. 
 6:16: Your voice is not there. 
 6:20: I am not able to hear you. 
 6:24: Able to see you, but I'm not able to hear you. 
 6:27: Yeah, can you hear me now? 
 6:36: Are you able to hear me? 
 6:37: Yeah, I'm like, I can hear you. 
 6:42: Can you hear me now? 
 6:53: Hey, like, can you hear me now? 
 7:46: Oh, am I audible now? 
 7:54: like, am I audible now? 
 7:58: I think, I think I'm not able to hear you. 
 8:00: There's some problem on your side. 
 8:01: still, like, you're not able to hear me. 
 8:03: Can you just check that? 
 8:05: like I'm checking. 
 8:06: It looks everything fine from my side. 
 8:12: Like, can I rejoin the meeting? 
 8:16: Bye. 
 8:22: I'm not able to hear you. 
 8:27: Can you join back Divya, if you're not able to hear me, can you join back? 
 8:30: Yeah, yeah, please. 
 8:34: Thanks for joining back. 
 8:42: So I was talking about the design pattern actually, right? 
 8:44: Public subscriber. 
 8:45: So do you, how, how you gonna apply here because 11 will be playing as a consumer, another will be playing as a role of producer and consumer. 
 8:52: So, how, how, when then we have to transfer some events between publisher and subscriber? 
 8:58: How, how it is happening between both of them? 
 9:02: like, firstly, I think, firstly, I think I don't know, like, who is coming on my side. 
 9:09: I. 
 9:12: Let, let me fix it I'm able to hear you now, right? 
 9:17: Oh, no, no, like ego is coming in my house like my voice is coming back. 
 9:26: Yeah. 
 9:30: So I'm putting myself on mute. 
 9:31: You can talk, yeah, yeah. 
 9:33: Still I am audible. 
 9:37: Yes, yes, you're audible. 
 9:38: Yeah, please go ahead. 
 9:39: Yeah, so, like, definitely, like, you know, I think, producer consumer pattern would be a good fit here for me, like, especially when we are using Kafka, for example, like whenever the inventory service detects a stock change, it particularly acts as a producer and then publishes an event. 
 9:55: So, so like, like, you know, the notification service acts as a consumer, processes that event and identifies which customer needs to be notified. 
 10:05: And another pattern that I can think of is, is something like a CQRS where like we separate read operations from ride operations and and like the inventory service manages stock updates while the like the notification service can maintain its own read model of product availability based on like the particular inventory events that we have. 
 10:29: So that, that actually reduces the need for repeated as synchronous API calls. 
 10:34: And we can also use something like an even sourcing, that, that could be another option. 
 10:40: So, yeah, like for this particular requirement, I would prefer something, the first that I would say like producer consumer and with the pops up because, you know, it's, it's simpler, a loosely covered and supports asynchronous processing. 
 10:52: So yeah. 
 10:57: Coming back to your experience with, with any AI assisted tool, right? 
 11:02: So do you also do any kind of, using Python, any tools like RAG or, Langchan Langraph, anything? 
 11:09: Have you implemented such kind of things as well in your projects? 
 11:12: Oh yeah, like I'm familiar with. 
 11:14: I'm familiar. 
 11:16: Could you please any use case that you have solved is any, any, any company has given you any use case which you are thinking is that OK, is the best use case for solving with lang chain land graph or RAG. 
 11:26: Oh yeah, so like real-time situation is like real time. 
 11:30: So could you please mute yourself like I'm getting. 
 11:33: Yeah, yeah, sure. 
 11:35: Yeah, like, so, like, obviously, like I am, I am familiar with Dragon Lang chain, particularly like how they can be integrated into Python backend applications. 
 11:44: So, like one practical example we use case that I have, like, I would consider is like, you know, internal knowledgeization for like enterprise teams, especially, you know, like, like I, I was working in pharmaceutical environments. 
 11:56: So like, you know, like teams often need to or like refer to technical documentation, standard operation procedures and, something like an API specification and. 
 12:06: troubleshooting guide. 
 12:08: So like instead of, you know, searching through multiple documents manually, like we build a rack-based application using Python, fast CP and Lang chain, and that particular application, you know, like that, that would and just approve documents, split them into chunks, generate embeddings out of it, and you know, like then after that like stored them in a vector database, so. 
 12:32: When a user asks, you know, when a user actually asks a question, it retrieves then the most relevant like passages and then send them to an LLM to, generate an answer with supporting references. 
 12:45: And coming to land graph, like I would consider a land graph if the workflow needs multiple steps, such as like retiring documents or checking, checking whether the evidence is sufficient or not, for trying a search and routing on certain answers for, human review. 
 13:01: So yeah. 
 13:05: OK, got you. 
 13:06: And what about your experience on build and deployment? 
 13:09: What kind of tools you're using for CICD? 
 13:11: How you'll automate this entire squad, right, so that there's no manual operations required on a day to day basis, in terms of build and deployment. 
 13:21: Yeah, in terms of building and deployment, like I focus on making the process repeatable and reliable, and like my experience is obviously in primary Python backend development. 
 13:31: So like I'm familiar with tools like interactions and Jenkins of CICD along with like Docker for quantizing applications. 
 13:38: So typically, typically the pipeline actually starts when a developer pushes a code to get. 
 13:44: like, we run automated checks, unit tests, and code quality validations, and like if those checks pass, like we, rebuild the Docker image and move it through the deployment process and like on the cloud side, I'm familiar, mostly familiar with AWS and like the role of, EKS in running content services. 
 14:05: also like Terraform can help provision infrastructure consistently like across environments. 
 14:10: So, yeah, like, you know, the goal is to automate as much as of build and deployment processes as possible. 
 14:18: so like the team does not have to perform repetitive manual steps every day. 
 14:22: So, yeah. 
 14:28: Oh, you. 
 14:30: sure, I think, I think I'm good. 
 14:32: I don't have any further questions. 
 14:33: I just wanted to know from you, do you have anything coming up in your mind, anything you wanted to ask me, before we can wrap up? 
 14:40: Yeah, yeah, like, like, first of all, like, thank you so much for, like, being there. 
 14:45: I have one question. 
 14:46: Like, since this role involves like distributive systems or AWS and something like AI assisted development, as you said, so I would like to understand like what the main priorities would be for the person, joining the team. 
 14:59: would the initial focus be more on, like designing and building new services or something like improving the reliability of, the existing system, so, yeah. 
 15:11: Yeah, so pretty much I think both, right, it's not only like, so whatever services we have implemented, so somebody should be able to understand those services and able to own those services, right, from the terms of our expectation. 
 15:21: The second will be, like like based on the new requirements are coming up, right? 
 15:25: And this is all like integrated environment, right? 
 15:28: It's not like isolated. 
 15:30: Implementing and then you're not talking right so generally services are talking to each other and they're just exchanging the information among themselves and that's why you're seeing a distributed architecture and whatever services you are implementing from the day when you a single line of code you're writing, you have to ensure that you're following the cloud native architecture, right? 
 15:45: And then this this be able to independently able to deploy into. 
 15:49: Into AWS container right and then you have to use Docker coordinators and then we have our own cloud native architecture right so you have to basically design this component within that boundary you have to utilize the maximum capacity of cloud and we do also have a separate. 
 16:04: they will be able to configure and make the system ready for you like 6 environment, UAT environment or production or pre-production environment, right? 
 16:11: So you, you know the process a developer, you should be knowing where to deploy your code. 
 16:15: So once you will be able to create a container image of your code, you should be able to deploy into respective parts and able to test the. 
 16:22: Right, so you have to also write a lot of test cases around so that, you should be able to get the healthcare, health status of your application where exactly we are, what kind of issues and all of that, and what is working, what is not working, and all right. 
 16:33: So like this is pretty much like end to end software development for new services as well as maintaining and handling the existing services because we have to look for changes in the. 
 16:42: Existing services as well, right, so it's pretty much like both, what we, what we have, right? 
 16:47: Got you, got you. 
 16:48: Like that makes sense. 
 16:49: I appreciate, the clarification, and I like the expectation is like not just a developer, you know, just to develop a service, but also something like to take ownership of it throughout the life cycle. 
 17:02: So yeah, like I would be, like yeah like I 11 next question that I have like the final question like what about the interview process from here on, like the rounds and like when, when I can hear back from you I can hear back from, yeah, so today is basically I get a technical evaluation and technical screening interviews, right? 
 17:19: And that's why I was asking more scenario-based question what you have done and what we are also looking for, right? 
 17:24: So I think after this, the next step will be you will be, like after this feedback because these sessions are recorded session, right? 
 17:31: So other technical explanation. 
 17:33: requirement To, write the discussion among, between both of us, right? 
 17:37: And then based on my comment, they will be able to call you for the next further round of discussion and make other status from you. 
 17:44: Oh, makes sense. 
 17:45: Makes sense. 
 17:45: Sounds good. 
 17:47: So yeah, like that was all from my side. 
 17:50: thank you for explaining the process and like for taking the time to discuss these scenarios. 
 17:57: Sure, Diva, yeah, it, it was a really nice talking to you and thank you very much for joining. 
 18:01: I can understand it's tomorrow morning for you, so thank you very much and have a good day ahead. 
 18:05: Same here with us. 
 18:06: Have a good day. 
 18:06: See you. 
 18:06: Same here. 
 18:07: Have a good day. 
 18:08: Thank you. 
 18:08: Bye-bye, Divya. 
 18:09: Bye bye bye. 
 18:15: OK. 
