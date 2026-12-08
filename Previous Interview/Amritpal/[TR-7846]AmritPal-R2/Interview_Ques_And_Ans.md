0:00: To here on a Monday, so take it as. 
 0:04: Yeah, so I'm with, just a quick couple of updates or a heads up, right? 
 0:09: So the while the client joins in. 
 0:12: I'm, from the HCL side to take care of the delivery for this account, OK, a few heads up on the call. 
 0:19: The video will have to be kept on for the duration of the meeting and, any questions around employment related, you can keep it limited to me or, CD, OK. 
 0:34: The client will not be able to answer anything on those anything on the project, feel free to ask the client any questions that you have around the project and the work, etc. 
 0:42: OK, anything on the employment related, please keep it restricted to the HCL contacts and, like, yeah, apart from this one, is there any other one? 
 0:55: No, no, this will be the final one. 
 0:58: I mean, the client so far is the only one, round of interviews, OK? 
 1:03: And, the other thing is I'll be dropping off post the introductions on with, you'll carry on with the client. 
 1:10: I'll make you and the client as presenters, and, once the interview is done, I'll loop back with the client for the feedback, and Siri will inform you on the next steps. 
 1:20: OK, sounds good. 
 1:22: OK. 
 1:25: Let's wait for the client to join in. 
 1:27: I'll be on mute until the time of it. 
 1:28: Yeah, thank you. 
 1:38: Please sir, we got Amrit on the line. 
 1:40: so, as usual, I'll meet you both to present, And post the introduction from Amrit. 
 1:48: I'll drop off and you guys continue with the interview and I'll look back with you for the feedback to share. 
 1:54: Yeah, yeah, somebody, please go ahead, give a quick introduction about yourself. 
 1:57: We'll take it from there. 
 1:59: Sure, so, like, to start, as you know, I'm, I'm calling from Mali, and I'm a senior, backend developer, with around 13 years of experience in like software development, primary focus on, Python backend development, APR development, microservices, database integrations, and, the enterprise, application development, and throughout my career, like I work with organizations across. 
 2:24: The different industries including healthcare, financial services, and enterprise technology and like my technical experience includes Python, Django-based backend development rest APIQL and SQL databases. 
 2:38: Apart from Django, I've also worked on fast DP and Fla, also like work on postcare SQL application integration, get automated testing and the CSCD practices. 
 2:50: recently, I worked for like Wisconsin Department of Health Services as like a principal Python developer. 
 2:55: Like, my responsibilities include developing, and also enhancing the Python-based, back end services, building the rest APIs, implementing the business logic, in, integrating the databases, supporting healthcare application workflows, and, one of my like key responsibilities is making sure the back-end services are like reliable, secure. 
 3:18: , as well as like a scalable and I work on the request validations, exception handling, database optimizations, troubleshooting the productions, and also, collaborating with the front-end developers and the QA teams to deliver the, quality solutions and, from like, as, like architectural perspective, a good understanding of microservices, or distributed application design, cloud-based, deployment and. 
 3:48: like containization tools like Docker and the Cubans. 
 3:51: Apart from that, I would like also worked as like a data engineer side on the backend development, particularly like how Django or like application can integrate with the Azure data breaks Fire Spark, or Delta Lake to support the larger scale processing and the analytics. 
 4:06: So that's a pretty much of me. 
 4:10: Yeah, thanks, good girl. 
 4:15: yeah, we can get it started, So, from Jengo side, right, let's, let's, talk about this end to end journey, right, how this end to end things happen. 
 4:29: Say react app calls my API, and then it sees some result back. 
 4:33: So what are all the things involved, and you can, you can go as deep as possible. 
 4:39: Sure, like, basically what we do, generally here is like, let's, like explain a complete request response cycle like from front end to the back end and like a back like let's assume like, we have a react application like, like where a user wants to retrieve some patient information. 
 5:03: So the journey starts from the react. 
 5:06: Content, like when a user clicks a button or like opens a particular screen, then react triggers and like an API call, usually using Axios or a patch API, like for example, the React application might call an end point something and using an STTP get get request. 
 5:24: So the, the request contains information, such as like an HTTP method, a URL or like a header or something, authentication token and any required parameters. 
 5:37: So once the request reaches the jango back end, so at first. 
 5:42: Passes through the web server and the like and the application server in like a typical pro production environment and then we, we might use Enggenic or like a reserve reverse proxy and like Unicorn as like a WSGI application server. 
 5:58: Then like the, the request is then passed to the Django. 
 6:02: And the first important component inside the general is middleware. 
 6:06: So middleware works, like basically as a, processing layer around the request response cycle. 
 6:14: So it can handle the security checks, sections, authentication, related processing, logging, course configurations, and other like cross pending concerns. 
 6:25: And after middleware processing like Django's URL resolves the checks the requested URL against the configured URL pattern and identifies the appropriate view and if we are like using the Django rest framework, so the request is handled through an API view view set or like another DRF view and at this stage. 
 6:49: we handle authentication and permission checks to make sure the user is, authorized to access the request, requested source. 
 6:57: And next slide, we value the, evaluate the incoming request, for example, if, if the request contains patient information or like a query parameters, then we use, serializers to, validate the data types required fees and business contents. 
 7:15: And once the, validation is successful, the request, the request, moves into the business logic layer, then I prefer keeping the business logic separate from the, view so that the code, code remains, reusable or also like the and see, testable. 
 7:33: And then. 
 7:36: the business logic layer communicates with the Django through like Django ORM. 
 7:42: And we might use PC SL or like another relational databases to retrieve or update the required reports and Django RN basically translates Python queries into SQL queries, executes them against the database, and, and then returns the results, as like model objects or like a query set. 
 8:03: And after after retrieving the data we use serializers to convert the model objects into the structured Jason responses and before before the response goes back to react, it passes through the response material. 
 8:21: like any required response processing take place and finally, the Django returns and STTP response like within like appropriate status code such as like 200 or for like success 400 for like the invalid input and 401 or 403 for the authentication authorization failures and then a reactor receives the Jason response and updates the component states. 
 8:49: Based on the state and then react renders the patient information on the user interface. 
 8:56: These are the end to intro. 
 9:00: OK. 
 9:00: So, in the rest API, how, how the rest framework ensures that I get API is not able to insert any record or create resources. 
 9:16: Mhm. 
 9:16: So in rest, like, basically, what we do, since like, the rest API is like completely we can say like Django rest framework like we'll execute the code into the get method is called like, in generally what like what we get. 
 9:32: And let, let me explain like the completed cycle. 
 9:35: So basically, we do something what we, what I like, like, like, at a framework level, like we, like, we control what operations an API can perform based on the STTP methods. 
 9:52: Like that is, intended for driving data post is like, generally used for creating record or, or we say put and patch like are used for updating records. 
 10:03: And at the framework level, general framework like provides a method falling through the API view, generate the API view and the viewer, for example, If we created an API view and implemented only the get method, DRF will like automatically reject the postport or like a patch or like a delete queries like with the 4 or 5 method like not not like allowed response and however there is like, one important distinction CRF does not automatically prevent a developer like from, writing queries, also like, database insertion logic inside the, get method. 
 10:39: So we need to follow the correct designs and enforce the behavior in our application. 
 10:45: OK. 
 10:50: So, OK, let's see. 
 10:53: So, Like our Jango API in response time, is, increased, like a period of time we see that it's increased when people are reporting that the system is slow. 
 11:09: So what are all the places that you look for in order to gain performance. 
 11:17: Basically. 
 11:20: like, generally I investigate some like in multiple layers. 
 11:23: Like, first I would look at the application monitoring and works like I would, check API response time metrics, particularly other response type like P95 and P99 latencies, request volumes and errors and, I would also compare the current performance with the historical methods to identify like, when the degradation. 
 11:45: Started and when it affects all APIs or like only the specific end point if if we have the distributed tracing tool like the application insights or open leary then I would use it to identify which component is consuming the most time. 
 12:02: And after that, like I would investigate the database performance. 
 12:06: Like this is one of the, we can say most common bottlenecks in the Django application, and I, I like I would check the slow SL queries, missing or inefficient indexes, full, full, full table scans, expensive joints, data disconnection, exhaustions, locking in the blocking queries, and on the Django ORM side, I would, especially look for the end +1 query problem. 
 12:29: Like for example. 
 12:32: if, if we are like, driving a list of healthcare records and like, accessing related patient information inside of like a loop, and then will might execute multiple database queries unnecessarily, then I would, use a select related method for foreign key relationships and pig fetch related method for the many to many or like the reverse relationships. 
 12:57: And how would you, what, what are, what, what will be your approach to say, if the queries are good, right, that they are efficient queries, then what are the next places that you look for, to improve the performance? 
 13:15: next. 
 13:17: next, I would say if already like, verified that the database queries are efficient, indexes are in place, and database execution time is like within acceptable limits, then I would move up to that and investigate the other components involving like the API request life cycle, and my, my next approach like would we break down the. 
 13:39: Total API response time and identify like exactly where the time is like being spent. 
 13:46: Like I would look at the general application level processing like I would profile the we can say view function service level serializers and middle level sometimes like the. 
 13:59: The database queries fast, but we, we spent significant time processing like the retrieved data in Python, for example, like, if, if we are like retrieving a large number of, we can say healthcare records and performing the complex transformation. 
 14:15: or calculation inside a serializer, then that can like increase response time. 
 14:21: So I will look, look for the unnecessary loose, repeated comp computations, excessive objects creation and, inefficient serializers and I would also investigate the external service calls and I would also look at the caching like if the application. 
 14:39: repeatedly retrieve the, the same reference data or frequently access information, then I would also consider the redi discussion. 
 14:50: Yeah Oh. 
 14:59: So I, as I say, I have, you know, it's like my application I released the first time, you know, there was a few users, and then the application is suddenly being, you know, open to everyone, and then we see a lot of traffic coming in. 
 15:18: So how would you ensure that even for a lot of traffic the system works fast. 
 15:26: like. 
 15:28: I would like generally I would approach it like from this capability and the high availability perspective like when an application initially has like a few users and like like and suddenly becomes available well like we can say much larger audience so we need to make sure the architecture can handle increasingly concurrent requests without detailing performance or like becoming unavailable first just like I would check first like the horizon. 
 15:55: Quantum scaling like, I would make sure that Java application is, designed to run across multiple instances rather than, depending on a single application server and, also, like the database is skillability I will also look at like event, if, if we, if we feel the Django or eventually the database can becomes the bottleneck so. 
 16:17: I would optimize the database connections, use connections pooling, review indexing, and make sure like the queries are efficient and for, for like, read heavy workloads depending on the database architecture. 
 16:32: we can consider, replicas to, distribute the read traffic. 
 16:37: I'll also make sure the database connections are like, managed worker does not overhang, the, the database. 
 16:46: And the third one again, the, caching like. 
 16:49: I would, introduce, red caching for, frequently accessed data, reference informations, and, other responses were like caching is appropriate. 
 17:00: So generally these reviews, repeated, repeated data queries and improves the response time. 
 17:09: Oh When would you not want to use ORM? 
 17:18: I guess, like, I would avoid using what I and like prefer raw, raw aspect for the database level operations generally. 
 17:29: Like, first is the complex queries, like if I'm dealing with the complex joints, multiple subqueries, window function on CTs, or like any, analytical, query. 
 17:39: Sometimes like writing raw SQ is like much cleaner and easier to optimize than expressing the everything. 
 17:46: Through ORM and also the performance critical operations like if an API is frequently accessed and profiling show, show that the ORM generated SL is inefficient. 
 17:58: So I would consider writing optimized SL directly. 
 18:02: And also, for the bulk operations like if we are inserting and updating, hundreds of or like a thousands of records, processing each record individually through the ORM can create unnecessary like overhead. 
 18:16: So in those situations, I would like to consider bulk create or bulk update method or database native bulk loading mechanism like such as post post SQL copy. 
 18:25: And also for the database, specific functionality, large scale identical processing is like, a word or or. 
 18:35: OK, and Can you tell me the difference between the clause and having clause in a skill? 
 18:41: yeah, like where clause is basically both are like we can say where and having is like we filters individual row before grouping, and whereas having filters aggregate results like after group bar. 
 18:56: suppose like we have, patient record tables and we, we want to find departments that have more than, like 100 patients. 
 19:05: So first we use where, when we want to filter individual records before aggregation and now suppose, we want to count. 
 19:14: Patient department wise and retrieve only those departments that are having more than 100 patients then like we were having like like we are we are like filters active patient records group by groups, the record by department and the having filter department where the count is greater than 100. 
 19:34: And one important thing is like, like we, we are gradually cannot directly filter aggregate results like count or some like we're having a specifically designed for that purpose. 
 19:46: So in simple terms, we are filter rules and having filter groups. 
 19:54: OK, so So say I have a. 
 19:58: Data coming from two sources. 
 20:00: So just say for example, stock price, stock market data coming from two different sources, Bloomberg or say, Bank of America. 
 20:09: So, and I store that separately in the two tables, but the structures of the tables are similar, right? 
 20:17: There is a, a stock. 
 20:20: Symbol and the cost price of the share right majorly these, these, these are the critical information. 
 20:27: So I if I need to create a reconciliation report between the sources, then what would be your approach. 
 20:35: I. 
 20:38: Like I would approach it as a data reconciliation program since we are receiving stock market data like from two different sources, as you told such as Bloomberg and the Bank of America. 
 20:52: And like storing them in separate table with similar structures, then maybe the objective is to compare the records, and identify matching and the like the mismatching value. 
 21:04: So like, first, I would understand and evaluate the data from both sources like, like we can say, I would. 
 21:15: Look at the stock symbol, price, timestamp, currency, and other relevant fields, even though the table structure are similar, and I would, I would make sure the data is normalized and then after I check, I would identify like a common key for deconciliation. 
 21:32: In this case, like. 
 21:34: the stock symbol alone might not be, sufficient because like the same stock can have, multiple prices like throughout the day and, I would also, ideally use a combination of the stock symbol and, market and standard as like a reconciliation keys. 
 21:52: And I would also compare the records using SQL and also check calculator reconciliation differences like I would also calculate the absolute price difference and potentially the percentage differences. 
 22:08: OK. 
 22:09: And what kind of queries that you would like? 
 22:13: Oh, like, I would primarily, say use the SQ joints, conditional expressions, aggregations, and the window functions depending on the reconciliation requirements. 
 22:28: what kind of joints, sorry. 
 22:32: What kind of joint when you apply? 
 22:34: like, first I would use the full out of joint to compare both sources. 
 22:39: this is my the primary query because, I want to identify matching records, price differences and report, missing from either like sources and also find only mismatched records. 
 22:52: Like if, if, if, if the business teams wants to investigate only the price differences, then also I would, use the left trying to, identify records present in Bloomberg but missing in the, the Bank of America and also, like generate, reconciliation summary using a Groomba like so. 
 23:13: the, the business team may want to know how many reports match and how many like failed reconciliation, and also before reconciliations, I, I also check whether either sources contain, duplicate stock records like for the same time sir and use window functions to identify the least price like per stock. 
 23:37: So, I say I have a report with say 100 columns and the data could be 20-30,000 reports can also be part of the report. 
 23:50: It's a daily data that comes in, and then it is exposed to front end. 
 23:57: So how, how would you design the API or, basically front end back end system. 
 24:05: So that you can effectively, you know, get the data showed in the report without the user noticing, delays. 
 24:14: No. 
 24:16: Do. 
 24:18: I would, separate data injections from the reporter driver's license. 
 24:24: the data comes in daily. 
 24:27: I would not process the entire data set like whenever like a user opens the report. 
 24:33: I would create a scheduled dataations pipeline which could, receive the daily data from the source systems, validate it, perform the transformations, and store the process, results in the database and. 
 24:47: If, if, if the data, volumes or the transformation complexity grows, then I would use the data breaks with the bias pack to process the, incoming data and store in like the results and data tables. 
 25:00: that way, the reporting data is already prepared before the user requests, and second, I would design optimized rest APIs using the Django rest framework. 
 25:11: Like I would avoid, returning all 100 columns and 3 30,000 reports in a, in a single API responses. 
 25:19: Instead, like, I, I would implement the, the server side the filtering, and sorting and the column selection. 
 25:27: And also, I, I, I, I optimize the database layer. 
 25:31: I make sure, that the filtering, sorting, and the pagination happen at the, database level, rather than like returning all reports into Python and, filtering them in memory. 
 25:44: Because now if the if if the user wants this report to be edited and traceable and auditable, what changes would you bring in, what changes I bring the the. 
 26:00: first, I do an audit trial at the database level. 
 26:04: when, whenever like a user creates, update or like any deleted record, then I would capture. 
 26:11: Who performed the actions, what was changed, and when it happened and why it was changed, and, like, for example, suppose a stock price received, from a Bloomberg at like $150 and authorized user manually collected like, it is $152. 
 26:31: So I would separate, like capture original value at $150 updated value at $152. 
 26:39: and also the user ID who made the change, timestamp of the modifications, the reason for the modification and source of the change, and I would store this information in a separate audit history table and, also, I maintain the version history. 
 26:56: I will not simply overwrite the original daily data. 
 26:59: I would maintain, the original source data and store user modifications separately. 
 27:06: or even maintain the versions record. 
 27:08: So these allow us to see the original value, every subsequent modification and the current approved and like say like for, for financials or the consultation report. 
 27:19: This is, particularly important, because we need to understand like how, how reported values change over time. 
 27:26: And I also implement rule-based access control like not, not every should be able to edit every field, so I will implement these permissions using the Django rest framework authentication and the permission class. 
 27:45: Yeah, I think we are almost to the top of time. 
 27:47: We have a couple of minutes left. 
 27:48: Do you have any questions? 
 27:51: Or, like at the project level we can say. 
 27:54: Oh. 
 27:56: I would like more about the, you can say that. 
 28:01: like in this application already built using the Jangu and the database and like a team, currently modernizing or expanding any existing platform. 
 28:13: It's a, it's a completely brand new, so not a more, more than one, it's, it's a brand new product development. 
 28:23: Apart from this, I don't have any questions right now. 
 28:26: And you'll be able to work out from Charlotte, sorry? 
 28:32: So what's the location I'm in. 
 28:37: OK, so will you be willing to move to to shine a light if needed? 
 28:44: no, no, no, I'm remotely. 
 28:45: I, OK. 
 28:49: OK, sure, no problem. 
 28:50: Thank you, thank you for coming. 
 28:53: Yeah, bye. 
 28:59: They cut 
