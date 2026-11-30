0:00: What about you? 
 0:02: And no complaints over here. 
 0:05: just, I guess get your level set here. 
 0:08: I won't be conducting the interview. 
 0:10: It'll be E Sean or someone from his team on the Wells Fargo side, and I'm just logging in to make sure everybody gets online, gets all their audio correct, that there are no technical issues. 
 0:23: But if there are any problems at all during the interview. 
 0:27: feel free to drop it in the chat, and we can, like, I can hop back on and admit people and do whatever I need. 
 0:34: Yeah, sure. 
 0:36: Hey, so I'm gonna drop now unless you Sean, is there anyone else from your team who will need to admit that was just, just myself today. 
 0:48: All right, cool. 
 0:49: Well, have a good one and let me know if there are any technical difficulties. 
 0:53: We don't, thanks, thanks. 
 0:55: Yeah, good afternoon. 
 0:57: Good afternoon, Sean. 
 0:58: So how's your day going for you? 
 1:00: Yeah, I'm good. 
 1:01: Today's pretty busy. 
 1:02: How, how is your day going? 
 1:04: Yeah, mine too. 
 1:06: Not that much. 
 1:07: Where are you located? 
 1:09: currently I'm in Hagersdorf, Marylands, Clifton Heights, Pennsylvania. 
 1:13: Oh Pennsylvania, Pennsylvania. 
 1:16: All right, so let's get right on to it. 
 1:19: So this is a technical point this. 
 1:21: I'm gonna have to ask you, assess, ask, assess some technical capabilities. 
 1:27: OK. 
 1:28: Let's start with your most recent, recent experience, because if I stop you and ask you more questions, I'll just like to go get through some of these questions, right? 
 1:37: Don't take it all the way, so I might stop you and ask you more questions. 
 1:42: So, like, in my current role at Corwell Health Lackland Hospitals, like, I work as a lead Python developer and data engineer focusing on the healthcare is, Corwell Health Lackland Hospitals. 
 1:58: Oh, OK, Pennsylvania, no, no, like, it's in Saint Joseph, Michigan. 
 2:04: Like I'm working as a remotely from, Pennsylvania, yeah. 
 2:09: So, yeah, so here we, my role is focused on like as a lead Python developer and data engineer, focusing on like healthcare data integration, back in API development and data pipeline processing. 
 2:23: And, I use Python and fast API to develop the rest APIs, PySpark for large-scale data transformations, and also, SQL for like data validation and complex joints. 
 2:35: And, I also do historical data management, with STD type 1 and type 2. 
 2:41: And on the AWS I work with ECS, Lambda, SNS, and also Dynamo D along with the CICD pipelines for deployment and testing. 
 2:52: And my role covers like development, testing, deployment, support and production, troubleshooting across the application and data layers. 
 3:02: Mhm, yeah. 
 3:05: OK, tell me about the architecture of the current application. 
 3:09: Any, mhm, yeah, sure. 
 3:12: So, so, basically, the current application follows, layered architecture with data injection, processing, API services, and AWS infrastructure. 
 3:24: Like at the data layer we receive healthcare data from multiple source systems. 
 3:29: And I use PySpark to validate, clean, duplicate, and transform the like data while SQL handles the joints, business rules and also historical setting using the SCV type 1 and type 2. 
 3:43: And at the application there are like I develop REST APIs using Python and fast API. 
 3:50: So, basically, these APIs expose the process data to consuming applications. 
 3:55: And like I handle request validation, exception handling, and also response formatting. 
 4:02: And on the AWS like we use ECH to deploy the deploy and run the Python API services and lambda for serverless processing and and the SMS for like event-driven notifications and dynamo D for like appropriate new SQL use cases. 
 4:21: And we also do have such CICD pipelines to like automate the testing and deployment across like environments and application logs that helps us to like troubleshoot failures and performance issues. 
 4:34: Good, good. 
 4:35: Now, now, now, Tell me about the different data structures in Python and where do you use what. 
 4:42: OK, OK. 
 4:43: So the different data structures in Python, like the main data structures I use are like list, doubles, dictionaries and sets. 
 4:51: Like I choose them based on like what, like whether I need to like I need ordering mutability, unique values or like fast lookups. 
 5:01: Like, list is like ordered and mutable, so I use it, when I need to store and Modify multiple records and like couple is like ordered but immutable so I use it for fixed values such as like configuration parameters or coordinate pairs that should not like change during the execution and dictionary that stores key value pairs and provides every order of like all of one lookup right? 
 5:31: so I use it frequently when working with API responses or like GSO data. 
 5:37: And another one, so, so tell me how the, how, how the OFN OF1 works works in the dictionary, right. 
 5:48: Yeah, how does it work? 
 5:49: How does it, the algorithm be able to get things. 
 5:55: So basically, dictionary lookups takes, average over one time because like dictionaries, uses a hash table internally, right? 
 6:04: So the average lookup complexity is over one and like, here the insertion and deletions are also like, over one. 
 6:12: And in the like worst case due to like hash collisions like hash collision operations that can take like off and time although like Python's hash table implementation is designed to like minimize that situation so and Yeah, what does, what does, how does the hashing work? 
 6:35: I mean, you may not know, right? 
 6:36: So how does it work? 
 6:38: How does the hash value created generated? 
 6:39: Mhm. 
 6:41: OK, so see, if I talk about the work of hashing, like the hash value is generated by Python's building a hash function like hash mechanism, which, what, what is, yeah, I know that there's libraries, but what it does, what does it do? 
 6:54: What does it do? 
 6:55: What happens in the memory. 
 6:57: OK, so like, yeah, what, what is it hashing like? 
 7:00: Let's say you have, you have a key. 
 7:03: What does hashing do? 
 7:05: like get into the detail. 
 7:06: How does it, how is it able to just go and get the records in the one shot? 
 7:12: OK. 
 7:12: Oh, let me give you an example. 
 7:14: Like, suppose like I have a dictionary where the patient ID is the like, is the key and the patient status is the value, right? 
 7:21: So, like when I insert, like, let's say P101 and its status as like, the value as active, right? 
 7:31: So, Python calculates the hash of like P101 and it uses that hash to determine like an index in the dictionary, internal table where it stores the key value and associated like hash information. 
 7:46: And later, like when I access what I say like patients T101 calculates the hash again and it uses it to find the like likely location in the table and also checks the key for quality to confirm it's like it has found the correct angry or not. 
 8:07: And the important point is that the hash itself is like not the memory address like it helps Python like find the right location in its hash table. 
 8:18: So if two keys map to the same location, Python handles the collision internally and checks the actual keys to like distinguish them. 
 8:27: And that's why dictionary lookups are like OF1, as I said, on average time complexity and the worst case can be like OFL. 
 8:38: OK, OK, so now I'm gonna give you the scenario, because you are working on the application, let's say. 
 8:46: transaction dashboard, let's say a penny, there's a billions of transactions, credit card. 
 8:54: Account, for example, tell me, how would you design. 
 8:59: So, so I'll give you the requirements. 
 9:01: As an account manager or the, the executive leader, you wanna come to our dashboard and see. 
 9:10: You know, how many transactions were processed and Things like that. 
 9:15: So, the problem is how do you process, how do you design for High volume data set. 
 9:21: What are the things you need to consider? 
 9:23: What are the things you would do to make sure your application can Query, render, or display data from millions of records. 
 9:34: OK. 
 9:35: So, in this scenario, like what I can do like, like, I would avoid like querying millions of records directly every time at, like, when the dashboard loads, like, I would optimize both the backend query layer and the front-end engine engine, right. 
 9:54: on the back end side, like what I can do is, like, I can use the Python fast API with SQL queries that filter by index columns such as, transaction date, account ID, and also the transaction status. 
 10:09: So, and I can use the pagination so that the API returns only the required records, like, for example, like 100 or 150 transactions per request, right? 
 10:22: And for executive metrics, like, I would maintain pre-aggregated results, so counts and total like don't require scanning the entire transaction table. 
 10:33: And for data processing like I, I would use the PSpark to process large transaction data sets in parallel and store the analytical data in parque on a street, right. 
 10:46: And I could also like use the Amazon red shift or like analytical queries over large data set. 
 10:55: And on the real side like I would avoid like traveling thousands of rows at once. 
 11:00: Like I would implement server sideation filtering and sorting and like use visualization so that so like only the visible rows are rendered in the DOM, the document object model, and like I would also like debunk search input to like avoid sending an API request on every keystroke. 
 11:25: So, if I give you an example like, let's say like if a bank executive wants to view like, fake transactions for like, like a particular day, right? 
 11:36: So the API filters the data at the, the like the database level and returns one page of the results. 
 11:44: And re reles only the visual transaction while somebody cards so like pre-computed totals and for monitoring like I like I would monitor API response times database query performance and also like front end rendering time to like identify the bottlenecks like where the bottleneck is. 
 12:05: So yeah, this would be my approach for this scenario. 
 12:09: What's the difference between server-side fascination versus the client-site faination? 
 12:13: OK, so the main difference between the server, like client-site Pation is like, like, see, basically the main difference is like where the data is fished and designated. 
 12:24: Like in client-site page, the backend sends the entire data set to the browser and really divides it into phases, right. 
 12:34: Like, suppose, like, for example, like if we have, I can say 10,000 transactions, then the browser downloads, let me ask you one more question, yeah, right, so let's say scenario is employment employee employee dashboard system, OK, OK, yeah. 
 12:52: So basic fraud operation, right? 
 12:55: Create employee, update employee data, activate employee, deactivate employee, right? 
 13:01: So maybe like anything, anytime you change something, capture activity log, worried log and stuff. 
 13:09: I'll give you a 2.1 or Claude, I'll give you a 2. 
 13:15: OK, and I tell you, yeah, go ahead and build the backing for me. 
 13:18: How long, how long will it take you? 
 13:21: Will it take you to build that solution, back in solution. 
 13:25: OK, so, like, if you give me a tool like, get a co-pilot or cloud, like, you know, co-pilot or Devon, Devin or Cloud, OK, so, I would estimate around like, I can say 1 to 2 days for a like basic, production minded employee management back end like assuming the like the requirements are like very clear and the data is and deployment like environments are like available. 
 13:50: I can use the Python with fast API and post SQL. 
 13:54: So first, I would define the like employee model and implement the cut endpoints, including the create, retrieve, update, and like also activate and reactivate operations. 
 14:05: And for do you, do you have any questions for me now? 
 14:09: Like, any questions? 
 14:12: yeah, like, Or any question like in this question or like in general do you have any questions? 
 14:20: So I think I'm good with the interview. 
 14:26: OK, I just wanted to clarify like, what would you like my roles and responsibilities if I like I'll be hired for this position like I just so the reason I ask you is. 
 14:37: Very aggressive area and we're building, we have the fasting API. 
 14:42: We have a Java stack, mostly in the front we use, React AI, right? 
 14:49: And a lot of, AI development here, right? 
 14:53: So we use the. 
 14:57: LLM-based solutions with some of these new Asiantic tools and frameworks but very aggressive so I, so the traditionally building something simple would take cover sprints, for example, building APIs and designing a table, right? 
 15:16: So but these days should be hours or days, right, so not a sprint, whole sprint. 
 15:22: So it's, it's a, it's a fun idea. 
 15:25: It's a big team, growing team, but the speed and quality, both, right? 
 15:32: So it's much expectation because we give you tools. 
 15:37: So, and the expectations are very high, right? 
 15:40: So, and, and, Just wanted to make sure. 
 15:46: It's mostly you will have a lead working with you, scrum master, it's a sprint, scrum sprints, right? 
 15:56: So daily stand-ups and, mostly riding a code using a co-pilot. 
 16:01: I don't want people to ride a code manually. 
 16:04: I want people to use a co-pilot. 
 16:06: We have a devil. 
 16:06: We have powerful tools, but these tools are no good if who's driving the tools are not, you know, don't understand, right? 
 16:14: So. 
 16:15: Me the tools, but the speed and the quality. 
 16:19: It's very, very busy. 
 16:20: It's not the environment. 
 16:21: You take a story and you take all but all the respect, right? 
 16:24: This is, I'm very technical. 
 16:27: I'm a manager. 
 16:27: I'm very technical, right? 
 16:29: So, and, I have. 
 16:33: Expectation is there, but, but you find a lot of guys, very technical guys here, right? 
 16:37: So we are, we're having fun and delivering massive amount of work. 
 16:43: Yeah, that makes sense actually. 
 16:45: Like, and I agree with that approach. 
 16:47: Like AI tools like Gita copilot are most effective when the like, developer understand the underlying architecture. 
 16:55: Yes, my, my suggestion, direction to guys is to start from the beginning to end, even design, modeling tables. 
 17:03: You start with the tools. 
 17:04: You find tools. 
 17:06: Don't take it, whatever tools it gives, right? 
 17:08: But start there. 
 17:09: If you sit down and try to draw a diagram, old days. 
 17:14: Probably take you like days, right? 
 17:15: People would probably take you the whole script. 
 17:17: Now I'm giving you an hour or two, you know, here's the requirement to go design the table. 
 17:21: Bring the diagram, right? 
 17:23: And once you have the diagram, just write, write some prompt and build the APIs. 
 17:28: Right, and go and do testing, right? 
 17:31: So that's the pace, that's the mentality I'm looking for, right? 
 17:37: Some people come and, We, we still have people who do things traditional way, very slow. 
 17:46: That doesn't work, yeah. 
 17:49: Yeah, and nice chatting with you. 
 17:51: Anything else, have, like, may I know the team structure, like if you don't mind. 
 17:57: The team structure is, it's a, it's a map, pretty big team, but team structure, you have a scrum master, right? 
 18:05: You have elite. 
 18:07: And we have engineers, and we do have a quality engineers too, right? 
 18:11: So we do the development, developers build. 
 18:16: tested in the dam environment. 
 18:17: Then we have a, our like the, the same, same team members from this current team to the SIT and then we give it to UAT. 
 18:26: Like UAT cycle goes for the UAT's business interests, and then we have a production. 
 18:33: Oh, that's a really good and yeah, that's all I have like, OK, thank you very much. 
 18:40: You have a great day now. 
 18:41: Thank you so much. 
 18:42: Yeah, you too. 
 18:43: Thank you. 
 18:44: Thank you. 
 18:46: I. 
