0:00: Yeah, I'm able to hear you. 
 0:02: Am I audible to you? 
 0:04: Yeah, you are audible to me. 
 0:08: Yeah, yeah, thanks a lot. 
 0:09: Thanks a lot, Ali. 
 0:10: Same to you. 
 0:11: Same to you. 
 0:13: I hope you're doing well. 
 0:14: How's the day going for you? 
 0:17: It's going great. 
 0:18: It's going great. 
 0:21: Yeah, OK, so I have we discussed, go ahead and, discuss about that, Sorry, your voice is breaking Ali. 
 0:42: OK, yeah, good. 
 0:44: Let me, let me disconnect and join again, OK? 
 0:47: Yeah, it's, it's fine. 
 0:47: It's fine. 
 1:01: I can hear you right now, yeah. 
 1:03: I hope I I audible clearly to you. 
 1:07: Yeah, I can hear you. 
 1:24: Any of it. 
 1:28: And I believe you are drinking. 
 1:30: I'm not sure. 
 1:32: You hear me? 
 1:33: Yeah, I can hear you, yeah. 
 1:37: OK, sounds good. 
 1:38: Yeah, sounds good. 
 1:39: So. 
 1:43: Could you please, describe a production change where you use a cloud code, GitHub, co-pilot, cursor, or similar tools, repository context did you provide and how did you validate the general implementation? 
 2:00: Yeah, so I would say really like, yes, I have worked on clot code intensively. 
 2:05: Like, if I talk about my current company, like current healthcare project I'm working on with at Plant Healthcare. 
 2:11: So, I recently wrote on like reporting API enhancement where like we needed to retrieve hospital performance metrics from like postre and expose them, them through like our fast API backing. 
 2:25: So I use dot code and GitHub copilot on like majorly I have used the dot code because they have provided me for, for like to understand the existing repository and like accelerate the initial implementation and I provided the relevant repository context and like including the project structure API endpoints like whatever existing API endpoints are there and SQLLKy models, identic schemas, service layer patterns and existing test cases. 
 2:58: So those are the types of work I have worked through that code and Just try to understand the existing repository, and I also explain the business requirement so that, tools could, you know, suggest an implementation consistency and without like existing existing architecture over there. 
 3:16: So the AI tool like I would say like helped like generate an initial fast API endpoints and request and responses schemas and SQL can query logic and. 
 3:28: Some test test cases also. 
 3:30: So, I reviewed, reviewed all, all of those, and I, I also reviewed the SQL joints, indexing requirements, like, existing, or existing, what are the exception handling should be there or input validation. 
 3:45: So, those are the type of things I have gone through that, and, like, finally, the changes went through a normal good review and CICD validation process after like, Pushing the code up also like a process like before the deploy deployment. 
 3:59: So those are my approaches I would say like as to use the AI tool to accelerate like development, but architecture decisions and good quality and security and I would say testing, those are the production readiness, is my responsibility I would say, and I treat AI as like my companion, yeah, so that's all. 
 4:21: Great, great. 
 4:22: OK, if you are, facing any difficulties to hear a voice or something like that, you get off your camera. 
 4:29: OK. 
 4:31: Yeah, sorry, let us know or. 
 4:35: Can you hear me? 
 4:36: Yeah, I can hear you. 
 4:37: Your voice is breaking a bit, so that's the reason I just didn't get it. 
 4:42: But you're asking about the, I mean, I can switch off my camera if needed, right? 
 4:48: Yes, yes, you need it, like, if you are, facing any difficulties. 
 4:55: I'm OK like that. 
 4:56: You're going off your camera. 
 4:57: Yeah, yeah. 
 4:57: I'm, I'm completely fine with that. 
 4:59: Otherwise, if anything needed like that, so I will ask for you. 
 5:03: I'll ask for that, OK? 
 5:06: Sure, sure. 
 5:08: OK, so, could you please, How you design a fast API in point that start a long running task and permitrate rate rise, how would you handle a validation of Christian And our status return in. 
 5:28: Your voice is breaking. 
 5:30: I mean like at last, like I, I didn't get exactly what you're trying to say, but I heard that fast API and point that, you know, start a long running task and permits you right, right? 
 5:43: So those, those kind of things you're asking, yeah. 
 5:46: So yeah, if I. 
 5:48: So, OK, OK. 
 5:52: Then, if I talk about that, like, I have, I have, I have like if I need to design that fast repair, then that starts a long-running task and allows the, client to refresh or check its status. 
 6:04: So, I have worked on those kind of things like, keeping the SATP request open until the task completes. 
 6:12: So, like in my healthcare project. 
 6:15: let's say like user request a large hospital performance report like covering the multiple hospitals and several months of data. 
 6:23: So that processing might take like a few, few minutes. 
 6:27: I, I, I wouldn't want the API request to time out, for some, for, for those, long, long duration. 
 6:34: So I would like to create a post endpoint like something like, slash task, where like a client submits the report parameters. 
 6:44: and first, like, I, I would like validate the request for using the parenttic checking, like, required fields, date ranges, like hospital IDs, user permissions, and once the validation succeeded then, I would like to generate a unique task ID and store the task information in the database with an initial status like timing and like. 
 7:09: Submit the actual processing to a background vocal like using something like salary with with reds or like approved messages message queue so but the API would like immediately returns. 
 7:24: 2, like, the school, like, 2202 accepted response. 
 7:29: it should, like immediately, respond to that and like along with the task ID and, and then I would like to provide the get get in point something like. 
 7:39: You can create the get, get, get end point and where the fronting can, you know, periodically check the status and then the status could be pending, running, or Completed or it can be seen. 
 7:55: So once the task is completed, then the result would include the result or reference to the generated report. 
 8:02: So those type of, end to end process I would follow. 
 8:05: And 11 important thing is that like I wouldn't rely on the fast APIs building in background task for critical or long long running production jobs because those tasks run within the application process and I would. 
 8:18: I would like to prefer a dedicated worker and persistent task storage for better reliability and scalability because I have worked on those things and it can create a problem when you rely on the fast APIs built in background task for critical long running production. 
 8:34: So yeah, those are the things I would, take on, I mean, work on, I mean implement so that I can get the proper response for the reliability. 
 8:48: as you are facing difficulties, so, you know, here from my end, I'm not sure it is connectivity issue. 
 8:53: I have just a copy paste the question here. 
 8:55: If you don't mind, could you please, go ahead and let me know? 
 8:57: Can you please, give you an example of, so post for SQL or SQL server where you improved? 
 9:04: What is the, execution plan. 
 9:07: And why did the selected index or query, revital. 
 9:12: OK, OK. 
 9:13: In that case, like, if I need to, like, so if there is a flow progress or SQL query is there. 
 9:19: So, that query was like, first of all, I would say that, query was like the driving matrix such as, like, patient admissions or, re-admission rates, like average length of stay, stay, stay across like multiple hospitals over a specific date range. 
 9:37: So the, the query was like taking longer than expected. 
 9:40: So it involve like multiple table joints or date range filters or aggregate. 
 9:46: Calculations over a large volume of healthcare data. 
 9:49: So I like started like through analyzing the query execution planning, like using the explain analyze function or method as we can see, and I noticed that postres was like performing like a sequential scan on like some large tables. 
 10:05: So instead of like efficiently using indexes, I, I, I also like found that something joints and aggregations were processing more records than necessary. 
 10:16: So, if I found this like to improve this, I, I, I would make a few changes like, first, I reviewed the filtering condition and applied the date range and hospitalspecific filters as early as possible because sometimes like we, we, we keep on receiving the data and but it's not. 
 10:34: Hope for we are, we are getting result on search like for any of the hospitals but we are searching for another one. 
 10:43: So then I, after that, like, then I try to introduce like appropriate indexes on frequently filtered columns or Or we can, I can say like particularly, particularly hospital IDs and reporting dates. 
 10:57: So, I also, I also will review the joint condition and reload the part of the query so to avoid the unnecessary data retrieval. 
 11:06: So those are the things I would do. 
 11:08: And another improvement I can make to retrieve only the required columns instead of like selecting everything. 
 11:14: I would like, yeah, I would like, first of all,, I, I would like like select the, like use that pagination in that and like wherever the application needed, detailed reports, so I, I can, we can use the page ination for that and after like, implementing these changes, I would, as I say, like I, I ran the screen analyze again and compared the execution plans and I verified that this was like using the, I would say, Intended indexes and reducing the unnecessary sequential scans and the number of rules processed. 
 11:53: So those are the types of approaches I would take and that's how I, I, I would identify the actual bottlenecks to the execution plan. 
 12:00: So yeah. 
 12:02: It is faith. 
 12:04: Great. 
 12:05: OK, so. 
 12:09: Do you, could you please let me know about You're drinking, OK. 
 12:19: You're facing the question. 
 12:20: I'm looking at the job because no, it was, it was like 3. 
 12:24: It was like 3 years you have completed already, at the time you were facing that, you know, unable to hear, so I try to, face the question for this. 
 12:34: do you have a hands-on experience? 
 12:37: yeah. 
 12:38: You're OK, correct. 
 12:43: Yeah, OK, yeah. 
 12:45: What you think about something, yeah, hands-on experience on what? 
 12:51: Yes, let me, let me check your resume. 
 12:57: If you have already mentioned you have experience with cloud code or comparative AT AI code coding tools, correct? 
 13:07: Absolutely, yeah. 
 13:09: Yeah, but you have not mentioned those, in your resume. 
 13:13: So, OK, I would suggest you to update your resume with those skills, OK, which is, our mandatory skills. 
 13:21: Absolutely, I will do that. 
 13:23: I mean, I think that, it's there, but, if you're saying that it's, not there, then I'm, I'm definitely going to update the resume for those because I have worked on those extensively, so yeah. 
 13:36: Good, good. 
 13:39: do you have a hands on experience with Model context of protocol experience in MSP server development. 
 13:48: Yeah, I've worked on the MSP server development and like I'm, I'm good with like I have worked with AI-based workflows where like LLM needs to, you know, interact with external tools and like from the MSP perspective, like MSP provides a standardized way for like AI application to discover and interact with external tools and resources. 
 14:11: So, my understanding like was like core MCP concepts, including like MCP clients, so tools and resources, and communication protocols. 
 14:21: So those are the things like I would say like for my hospital performance metrics in my project, like I have worked on those and such as like, as I say, like you're driving hospital performance and generating reports through MCP server. 
 14:36: I have worked on that. 
 14:38: And that AI client can discover those tools and understand their input a schema and invoke them like when whenever required. 
 14:46: So yeah, that's what I have worked on. 
 14:48: So I have hands-on experience on that. 
 14:51: Sounds good. 
 14:52: So, you have experience with Python, correct? 
 14:58: OK, so is this your primary language or you have some different, primary language you have work? 
 15:04: No, no, it's my, I would say the strongest hands-on experience with I think. 
 15:09: So yeah, yeah. 
 15:14: OK, I'm done with my, questions, Sweniva. 
 15:18: OK, I would like to talk to your profile. 
 15:19: I'll, I'll let you know once I'm, Then with your submission, I'll, I'll keep you posted. 
 15:27: OK, OK. 
 15:27: No worries, thanks a lot then. 
 15:30: do you need my updated resume, then? 
 15:34: yeah, if you could, update those skills which you have mentioned, and it's not, if it is, man in, in job description, you can see the mandatory skills but not, updated in your resume. 
 15:45: So could you please go ahead and update your resume sharing that would be great to anyone. 
 15:49: Yeah, absolutely, I will, I will surely make that. 
 15:52: Yeah, I will do that and send you ASAP, yeah, sure, sure. 
 15:56: OK, thank you. 
 15:57: It was really nice meeting you to see you. 
 15:59: Same here, same here, yeah, have a great day. 
 16:01: Bye bye. 
 16:02: Take care. 
 16:03: Yeah, see you later. 
 16:04: Bye bye. 
