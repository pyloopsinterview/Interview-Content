0:02: Yeah, good morning. 
 0:02: Yeah, am I visible to you properly? 
 0:08: Yes, yes. 
 0:10: Only I just started you with the background. 
 0:13: Oh sorry. 
 0:16: remove the background for that. 
 0:19: I I'm gonna pick Also, I'm, I'm, I'm starting the recording. 
 0:25: It is necessary for audio purpose. 
 0:31: no it's good. 
 0:34: Yeah, I. 
 0:37: But please. 
 0:41: OK. 
 0:43: OK, I'm good. 
 0:44: Yeah, I'm my share of guy Paul. 
 0:47: here in SCL I'm working as a senior technical lead. 
 0:51: I'm almost 10 years of experience as a senior technical lead. 
 0:54: So, yeah, that's, my intro. 
 0:57: let's quickly start with your introduction. 
 0:59: What kind of expertise do you have? 
 1:03: to your project and your roles and responsibility in that project. 
 1:06: Sure, sure, sir. 
 1:07: So like, I have around 13 years of experience in software development and, like primarily in Python backend development, mainly like, like technical skills include like the Python, Django, fast API, the microservices architecture, SQL, and the new SQL data. 
 1:25: Services on the cloud technologies and I also experience with like the Docker Q CRC departments and the methodist and like recently I worked with the project with the discussion Department of Health Services like as a principal Python developer. 
 1:40: So, set up basically the project is like the family relationship matching platform basically. 
 1:48: That helps to the identify whether the demographic records like from the, from the different systems belongs to the related individual. 
 1:58: It supports the healthcare and the public service programs by like improving the accuracy of like record matching and then making the the information revival more, more reliable. 
 2:12: like for example, we can say Imagine like, like a healthcare program has a person's information in two different systems, but like the name of address is like slightly different in like each system. 
 2:26: So our application is basically receives a request like Through a rest API validates the incoming data, applies the business rules and retrieve the relevant demographic attributes like from the database like to, to help the determine whether, whether those records are like related and generally we focus on data accuracy like secure secure access and. 
 2:55: Avoiding unnecessary database queries and well like the processing, the large data sets and like. 
 3:02: like, from a technical perspective, we use Python and the Django for the back end, backend business logic and the API processing and, also like I work with SQL, databases and the, and the big query like for the data retrieval and and article use cases. 
 3:19: And we also use managing technology such as Azure Service, the rabbit MQ or like Kafka depending on the workflow like to support the the asynchronous processing and the communication between the services. 
 3:36: Yes, OK, I'm good. 
 3:37: I mean, how many years of experience do you have in Django? 
 3:41: like almost 7 years of experience like I have in Django. 
 3:47: OK, yeah, 6 to 7 years, yeah. 
 3:50: Yeah, yeah, and also like, 6 to 7 years in the past 8 years. 
 3:58: OK. 
 3:59: And do you have experience in data breaks? 
 4:02: yeah, I also like around, 3 to 4 years of experience in databas also. 
 4:09: OK, so, just to for an introduction, you have mentioned that you, you're processing the large, data, right? 
 4:17: So can you please elaborate how you're processing the large data, how you're validating the data, and, you know, after the processing, how you use the data and in the API and then send it to the front end, what are the processes thought, Sure, like, see. 
 4:36: Talking to our large data like in the recent project like we are like we deal with the large volumes of the the demographic data so like the main focus is how much how much data in terms of means how much data, how many of those maybe how many records like. 
 4:56: Generally we say we believe it's like millions of demographic records like depending on the data source and processing like workflows or like generally it's like half a million data like. 
 5:10: So, and like the volumes can be the several million rows, and we use the data breaks and the past part like to, process, large data sets like in distributed batches like rather than just loading everything into the memory at once. 
 5:26: For example, Shara, like if we are processing around 5, like 2 to 3 million of records like we perform data, validation, standardizations, duplicate checks. 
 5:38: And like the matching operations, so we stored the process data in tables and expose like expose the required results through the jungle SCPIs and the API basically does not return millions of records in a single response. 
 5:53: Like instead, we use filtering and paging nations to return only the relevant records requested to the front end which helps to maintain the good API. 
 6:05: Got it, got it. 
 6:06: I just wanted to know how you do the validation, data validation. 
 6:12: like, from the validation perspective, like, basically, we like, generally validate the data at like multiple stages, like, first, like when we ingest the data, like we check the, like, schemas or we can say mandatory fees, data types, or like the, the null values and the data formats like for example. 
 6:34: like, if, if a date of, if like a date of birth is like expected in a like a specific format, but the incoming records contains like an invalid date or like we flagged that record. 
 6:46: And yeah, and second, like we perform data quality checks using like the Python and the pass packs like we, we check for like the, the, the duplicate records, inconsistent values, invalid formats and like, like missing demographic information and we also, the standardized fields like the name, addresses, like the dates so that the. 
 7:12: Records are like different sources can be compared consistently and like like for the large data assets and databas like we, we like apply these validations across like the distributed data data partitions so, valid reports continue through, through the, like the, the transformations and the magic processes and, while like the invalid records are like separated into like quarantine or the error data sets like for the like the investigations and the reprocessing and the, finally, like, at the API level, like, like, usually we use Jango rest framework serializer or the pionetic models in the past API like to evaluate the incoming request and, OK, yeah, so, update, you are doing, valuation for the data. 
 8:08: How much time it takes for, half of a million data. 
 8:14: talking to the time, like it depends on the complexity of the validation rules and the infrastructures like we are using like around like like around like for like the file flag records approximately takes like 2 to 5 minutes like for the basic validations using files fight in the database depending on like the cluster configurations and the validations like the complexity. 
 8:42: Cluster itself takes 4 to 5 minutes to running up most of the time like yeah, like if we are performing complex transformations and the demographic matching, it could take longer, like maybe around 10 to 20 minutes. 
 8:58: OK, so, see, now the scenario is I don't, I, I have to optimize that one. 
 9:04: The client requirement or the business requirement is like it should be validated within. 
 9:11: Minimum 1 2nd. 
 9:12: What will be your approach to optimize those, you know, query and other things? 
 9:20: see. 
 9:22: On, like, basically, like if, if the business requirements to evaluate the 5 Flag records within 1 2nd, like. 
 9:31: like my first step like would be understand like whether that one second SLA applies to like validating the entire data set or like just an individual sorry to interrupt you, not in 1 2nd, 1 minute actually take almost 30 to 60 seconds, 30 to 60 seconds. 
 9:49: It should within the 30 to 60 seconds it should validate. 
 9:53: Yes, considered at least 2 to 3 lakhs record, 2 to 3 lakhs record. 
 9:59: With almost 200 kgs, 200 kgs means 200 columns, 200 with 200 columns. 
 10:08: Yes. 
 10:13: basically if we have around like 2 to 3000 records and each record contains approximately 200 columns, so I would first. 
 10:25: Look at the overall data volume and the complexity of the validation rules. 
 10:30: Like, with that many columns, I would not validate every column in the same way. 
 10:36: Like I would define the schema and also applying only the required checks to each field, such as like a null checks, data types, the format validations, and also the business rules. 
 10:47: In data breaks, like I, I, I would use the 5 pack to process the data in parallel and also I would select only the column needed for like a particular validation step, avoid unnecessary transformations, and also cache that is fine. 
 11:03: That is fine. 
 11:05: That is the thing, but I just wanted to know what will be an optimal. 
 11:10: what will the technical things, technical steps you will do to optimize this, you know, this theory or this process you get, technically, like, I would focus on it like, like first I will focus on the data breaks. 
 11:28: Like I would use this part execution plan with the. 
 11:30: Explain function and the UI to identify like expensive stages data shuffling and discue partitions and I would also like to optimize the transformations. 
 11:42: I would use the building pass path function instead of Python, UDF avoid unnecessary collect collect operations and also, the combined transformations where possible. 
 11:53: Apart from that, I would also select only the like the required columns at each stage like to reduce the memory usage and the data movement and, I would also tune, do the tune part partitioning. 
 12:05: Like I would check the number of a number and the size of partitions, about the, we can say excessive, repartitioning and, use the, we can say broadcast joins and when, one data set is like small enough and, like for, for like, repeated operations I would consider caching only like, like. 
 12:26: And it actually reduce the execution time I also do like optimize the validation logic like instead of running 200 separate operations or the database queries like for like for every, record, I would like group compatible validation rules like into like an efficient expression, use, use. 
 12:50: That is, that is fine with the database. 
 12:52: OK, now consider the Python coding, right? 
 12:55: Yeah I'm gonna say that you are uploading the data in the CSV file. 
 13:00: Same process in the validation. 
 13:02: whenever the user load the file, immediately it should validate, right? 
 13:07: And, same scenario, around 2 to 3 like reports, right? 
 13:12: It should validate. 
 13:14: Within almost 270-40 seconds and also many errors then we have to show all these errors. 
 13:21: OK, so in, OK, that that part is fine all these things we, we can do in the Python for Python knowledge le is framework, how, how, how we can optimize the. 
 13:34: in the Python code, like, for like the optimization, like if we are doing the entirely in the Python and Django like without the data breaks and, and the requirement is like, is to validate around like 2 or 3000 records like from a CSV file within the like 30 to 40 seconds, I would like to optimize the file processing pipeline itself and Like I would avoid loading the entire CSV, like, into like the memory using pandas or like reading it all at once, and I would also like use the Python's built-in CSV module to read the filing chunk so like. 
 14:12: We can like control memory consumption and like I would optimize the validation logic instead of like the evaluating each field through like the multiple function calls like also compile the reusable validation rules and apply them efficiently. 
 14:30: I also use the bulk, database operations. 
 14:32: Like if we need to check the existing records, I would like, fetch the required references data in in batches, like instead of, query, query the data sets like for every CSV rule. 
 14:45: And also like, if we are like saving valid records, I would use the Django bulk create, method or like the bulk bulk update method like instead of saving each record, individually. 
 14:58: OK. 
 15:00: OK. 
 15:01: Thank you. 
 15:02: So yeah, that is fine. 
 15:06: so, can you please explain to me how the Django architecture works and what is the request and the response flow in the Django architecture? 
 15:15: like the Django architecture is basically like, follows like the all the MVT like MVT architecture like which stands for like the model view and like the template like it is simpler basically we can say like but Django uses its own terminology like it is similar to MVC architecture. 
 15:34: Suppose like we have like web applications like where the users uploads a CSV file containing around 3000 records and like we, we need to evaluate that data. 
 15:45: like, first, like the user, like, see, uploads the CSV file through the front end. 
 15:50: Then the request comes to the Django, like, through the, through a, through a URL, and Django URL is like, dispatcher checks like. 
 15:58: which view should handle that request, and next, basically, the, the request reaches the view layer. 
 16:06: The view contains the application logic, and in our case, like it receives, the upload file, checks like, the weather, like the that is fine that I, I just wanted to go, MUT architecture, how it's worked, OK, as you mentioned, just like. 
 16:23: Even when we upload the file through the it's goes on a particular views, right, but how the Django knows key we have to create this particular URL file, then we have to map this URL pattern. 
 16:40: Then after that from where it goes for a particular views, right? 
 16:45: So how the change all these things. 
 16:48: Mhm. 
 16:49: Like Django handle this through, like, like through a URL dispatcher, like which is also called like a URL resolver. 
 16:54: Like for example, suppose our fronted uploads a CSV file to like slash API slash upload CSV slash. 
 17:02: So first the request one question, one question. 
 17:08: Consider that instead of the URL.pf file I don't have it in my project. 
 17:14: I don't have the URL.p file. 
 17:16: I have a route. 
 17:18: PF files. 
 17:19: OK, so how, how, how it will work. 
 17:25: like Basically, like Django does not like, strictly require, like a routing configurations to be named the URLs. 
 17:34: file. 
 17:35: So, like, generally here we can make it the rout.py or like anything else, but the Django needs to like know like where the routing configuration is like defined. 
 17:46: For example, like suppose like I have rout.py file like inside my application. 
 17:51: And inside that file like I define the URL patterns using the Django path functions and like map map them to the appropriate view and like after that if the project does not have the main main URLs.py like either than the the entry point must be configured directly for example, we say like the projects root URL comp setting can like we can say 10 point. 
 18:20: To the Python module containing the URL patterns and also like we we if we if we are like using the Jara framework like with a router like we can register user like throughout that the we can say the router and it automatically like generates the corresponding URL pattern so The important thing is actually it's not automatically have pattern validating URL matching is doing automatically, but it will not automatically find the particular file, right? 
 18:55: We need to tell them which URL I'm using, which viewer I'm using, which view file I'm using that we frontly needs to tell to Django in the setting of clear file, right. 
 19:10: All the sets we have in that and Consider the other scenario. 
 19:16: I don't have the setting.p file. 
 19:18: I have a configure.p file file in my configure file. 
 19:21: Then how the Django will work? 
 19:24: like, you, you, you exactly, say, right, like, basically someone needs to know like which URL configuration models to like load and, we specify that the settings.py using the, root URL com setting and like, and the configure them like basically once I configure the root URL conference settings.py. 
 19:46: Django uses that settings to identify like the, the Python module containing the URL patterns and like, like for example if we say URL root URLs like my project.or for example, like just random things then now, after that, when the STTP request comes into the Django application, Django receives the request through it's like web, web server interface such as like the. 
 20:12: the WSGI or the ASGI. 
 20:14: So the request passes through, through the, the configured middleware, and the Django uses the URL resolver to match the requested path against the URL patterns defined in the myproject. 
 20:26: route. 
 20:27: And, if the URL matches the pattern, Django calls the associated view function is fine. 
 20:36: That is fine. 
 20:37: OK, that you already mentioned, right, but my question is how the time who knows this, right? 
 20:42: We need, as I said, we need to explicitly mention in the setting that we are in the URL pattern where we have the URL file, the URL. 
 20:52: URL.p file. 
 20:54: And instead of, instead of that you can mention any file over there which, obviously it will take the URL in that particular files with you can import the file and you can import the other models and they include whatever the file is there. 
 21:09: That URL matching will be happen right again in the setting of PRI file also we need to explicitly mention which setting you have to use, right? 
 21:20: For example, in the microservice architecture, I have a different service for the different for the different microservices. 
 21:28: Then I have to explicitly mention which services are always said, right. 
 21:33: So that is the, I just wanted to know how it works but yeah that's fine. 
 21:37: So I mean, can we do the multiple database connection in the standard application multiple database connect connections and connections. 
 21:50: In the application, yeah, absolutely. 
 21:55: OK, OK, fine. 
 21:57: Then how do you manage to migrate and migration so much, like how are you? 
 22:04: How do you manage the mileage command. 
 22:07: Oh, see, I have one just like, let me explain. 
 22:11: I, I have a, suppose e-commerce website, right? 
 22:15: we have a different services like, checkout or the product the customer details, right, for, each, services I have a different database. 
 22:25: means order have a minus scale database. 
 22:28: product have a post scale scale, and, order product. 
 22:34: The customer have a MSSP database, right? 
 22:37: So when the migration is happening, so it's particular database changes should apply to the particular databases. 
 22:45: So how you can manage those things. 
 22:50: like, generally, in this type of situation, like, like, I would manage migration using these separate database configurations and the database, router in general. 
 23:01: Like, for example, like, suppose, like our e-commerce application has 3 databases like MySL for the orders, post the SL for like the products, and SQL, server, like for the, for the customer details. 
 23:14: OK, so like, first, like I configure all 3 databases in Django databases, settings like which separate aliis. 
 23:23: And such as like the orders DB, products DB and the customer DB. 
 23:28: Then like I, I create a like a, create a database router that maps each app like to its respective database and in our like the routers, DB4 read function or DB4 write function like methods like I I like specify like which database should like handle queries like for each application. 
 23:50: And in like allow migrate method like I, I, I control, like which database is allowed to receive a migrations like for each app, for example, like, like when I run the Python manage.py migrate, like the database orders DB so Django applies only the migration permitted for like the orders app or like the MySQL database. 
 24:16: Similarly, like, I run the migration command like for the product DB and the customer's DB and the and the routers like ensure that each applica application's, tables are like created in the, in the, current databases. 
 24:31: That's fine. 
 24:32: That's what I got your answer. 
 24:33: Perfect. 
 24:34: So what is the main difference between prefix related and, select select related, prefix related or. 
 24:42: see, here is basically like the major difference is like, the, select related and the prefect related are like used to basically optimize like the, the database queries and avoid the, we can say the end plus one query problem, but they work like, differently like, selector related, method method is like used for like the foreign key and the 1 to 1, relationship like it performs like a, like a SQL join and it tries the related data in a single query. 
 25:13: And like the perpetrated is like used to like many to many and reverse foreign key relationship like it executes the the separate queries and joins the resulting Python. 
 25:28: OK, fine. 
 25:31: what is the difference between interview, usage, and views? 
 25:35: , sorry, generals, API will say, sorry, API view few states, and, generally it, see, basically API view is like, generally it gives like, like the direct control over the STTP methods like, get postcode and the delete. 
 25:55: For example, like, like, if like I'm implementing, a CSV upload and validations API, then I can define a post method to, process the upload file and, like return all the validation errors, and I have like to implement the request handling, logic myself. 
 26:14: , the view set, no, the other one, view set, yes, yeah, Vi set is like groups of multiple related actions into a single class, like, like, like a product view set can define actions like, listing products, retrieving a product, creating, and, like a product, and, updating it and deleting it, and we typically connect it like, it to a, a router which generates the URLs automatically. 
 26:44: And the general view set, it's like generally it provides the view set the structure but does not automatically give all, all the like the standard credit operations like we combine it within that makes sense. 
 26:56: Sorry, I mean, yeah, I got it. 
 26:58: I have very less time because, at 6 p.m. I have a, a client meeting. 
 27:03: So, OK, how you do the web shot means very quickly, can you please explain how you're doing the authentication and authorization. 
 27:13: Like, basically, authentication, like, like verifiers like, who, who the user is. 
 27:21: Like, for example, I can just like, use the JWD authentications when, when like the user logs in like the valid credentials so the backend issues can like, access tokens for like subsequent APIs because the, the front end, sense that the token in the, authorization header. 
 27:38: And the BRA token and the like we can say the DRF validations and authorization also like determines whether the authenticated user is like allowed to do I use permissions such as like is authenticated the the custom permission permission classes and rule based checks like to control access to the specific end points and the resources. 
 28:02: OK. 
 28:03: What are the different types of tokens? 
 28:06: like types of token is basically, like the access token, refer tokens, JWT tokens, and the DRF tokens is like, like, access token is like used to access the, the protected APIs and it, it's, short-lived, usually like for a few minutes. 
 28:22: The refresh token is like used to obtain a new access token without like requiring the, the users to log in again and a J like a JSON web token that contains claims and, claims and then, like digital use and it can like use to access token or, depending on the implementations as a, like as a refresh token and, DRS is like the Django frameworks like built in token, the authentication uses are like a simple token associated with the user. 
 28:55: OK, some basic Python questions. 
 28:59: what is the difference between, a generator and iterators? 
 29:04: Oh, I see. 
 29:06: In Python, like, basically, generator is like we can say like, it is like a simpler way to create an, like, iterator basically automatically maintain its execution state like between the, the yield states when we, we're like as in like creating a custom iterator like we typically, implement the iterations method ourselves and. 
 29:25: Iterator is like an object that let us like access the element one at a time using the the, the IE method and the next method like a generator it's like simpler way to create an iterator using a functions with the, you know, with the yield keyword. 
 29:48: with the equivalent or iterated with the equator. 
 29:51: No, no, I'm saying it. 
 29:53: No, no, basically. 
 29:56: what we say like a with a generator is a type of iterator, but the main difference is like how we create them. 
 30:04: Like a create, an iterator is an object that implements the, the item and the next method and generator, a generator is like, we can say a created using a function within with, with the yield keyword. 
 30:23: OK. 
 30:23: OK. 
 30:27: Just can you please hear this. 
 30:44: And it's visible to you? 
 30:47: I know, I don't. 
 30:49: No. 
0:00: OK Hello. 
 0:38: yes, I'm with. 
 0:39: So I'm with I have two lists, list 1 and 2. 
 0:44: I want the output should, yeah, in the chart you can see, oh yeah, the output is 1.5. 
 0:51: Without using any predefined function, predefined logic. 
 1:03: you can open any Python editor and you can, you know, that you can write the code or you can explain it. 
 1:28: I'll write back A. 
 1:30: Give me 2 minutes in the second, you can write to court. 
 1:35: In the meanwhile I'll write to. 
 1:38: OK. 
 2:20: Oh, I'm, yeah, that's fine. 
 2:35: No worries, you can test your output in the chat, OK, after some time, I'll take that one. 
 2:42: do you have any question for me? 
 2:43: I'm, I'm done with the questioning. 
 2:44: Yeah, like, apart from that, like, is there any technical rounds or like, for this, like apart, only clients round will be there. 
 2:54: Maybe be manager or client round will be there, but yeah, it means HR will give the. 
 3:01: you know what are the next steps for this? 
 3:03: Sure, sure, sure. 
 3:04: So I will write the code and paste the code inside, OK. 
 3:09: Sure, sure, sure, yeah, I'll, I'll get back to you on that, yeah, so like, should I write the whole code and paste in the chat. 
 3:20: Very soon, yeah, sure, yeah. 
