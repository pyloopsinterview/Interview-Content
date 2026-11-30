
0:00: Got you. 
 0:00: Well, hey, thanks for taking time out of the day to, meet with me and talk to me about this, I'll let you know how, how I like to run these. 
 0:08: I'll do a brief introduction of myself and the opportunity, and I'll hand it over to you, and you can give me a brief introduction about yourself and what you've been up to lately. 
 0:16: Then I have 4 or 5 questions to ask you, and there'll be time at the end for you to ask me whatever questions, but if you have a question throughout, like, feel free to, to ask. 
 0:26: How's that sound? 
 0:26: Sure, sure, Jay. 
 0:29: All right, cool. 
 0:30: So a little bit about myself. 
 0:31: So I'm in Austin, Texas. 
 0:33: I've been in engineering for over 25 years. 
 0:37: OK. 
 0:48: The business is wanting to do, oh, did I lose you? 
 0:52: Yeah, so, like, as you know, my name is Saroja Janta, and like I have around 13 years of experience in software engineering, folks like development and the cloud architecture and like the technical leadership. 
 1:07: my core technical expertise includes like the C,.NET, React, Python, GraphQL, DW, AWS, on the Cuban needs, and, most recently, like I worked as a lead full stack engineer at Liberty Mutual, like where like I focused on enterprise. 
 1:24: the insurance applications, the back end services, data integrations, and the, like the production, reliability, and I've also experienced like relevant to the stop loss platform, particularly like the, claims processing workflows, the, the data validations and also, like eligibility checks and the business rules evaluations and the integrations between the enterprise systems and, like, from an, the architectural perspective, I focus on separating the APIs, business logic, and also the data, data access and the external integration so that like basically the that application remains the like. 
 2:07: Maintainable and easier to test and beyond development like I have coordinated like a 66 to 7 member teams consisting of like 3 offshore engineers, 2 onshore engineers, and one QA and basically here, my approach is hands on. 
 2:26: I have to clarify the requirements, make technical, decisions, review the code, resolve the, the integrations, issues, and yeah, that's pretty much about me. 
 2:38: Cool. 
 2:38: Hey, thanks for that. 
 2:39: So I think I got cut off. 
 2:40: I didn't actually finish about like what we're doing here and, and, and whatnot. 
 2:44: So I'll, I'll finish that up because one of my questions depends on it. 
 2:48: so we're, we're moving off a legacy stop loss system that's 15 years old. 
 2:54: It's a black box to us. 
 2:55: It's third party owned, right? 
 2:58: and so Metro decided to do that about a year ago, and, what they wanna build is they wanna build from, from scratch, a stop loss platform that has a lot of AI in it to take over a lot of the manual processing that our underwriters and claims folks do. 
 3:16: We get like Tens of thousands of files in every year, and some of these files are thousands of pages long and it's all unstructured. 
 3:25: and so what we're trying to do is solve that problem with AI, and there's other files that commit to, but, do that initial pass, right, with human in the loop, so we don't have to manually go through every single one of these because like it's totally not scalable, right? 
 3:40: And the idea is that if we can process more of these and get confidence in that with the human in the loop, then we'll be able to quote more business and win more business, right, and therefore grow the business. 
 3:51: so that is kind of the idea and of course, we'll, when we build it, we're gonna use AI and the SDLC and try to get, you know, more done at a time, So that's really the opportunity, and part of it is that we're gonna bring in probably an outside build partner to help. 
 4:07: So we initially started with Deloitte and they helped us with the architecture and a lot of the requirements for the entire build and whatnot, and now Deloitte has gone away and now we're looking for a new, a new partner. 
 4:18: That means we're probably gonna have maybe a mix of. 
 4:21: On shore, offshore, near shore, I don't, I don't know what it is. 
 4:23: We're just still trying to decide, but nonetheless, it's going to probably be like 20 to 40 contractors that we're going to bring on board to help out, because we have a pretty aggressive timeline for July and a pretty big backlog for that same time frame. 
 4:37: OK, and so what I would love to hear from you is. 
 4:42: Have you worked with contractors, and if you have, can you walk me through how you hold them accountable, to the outcomes and to the quality and if you have a specific example of how you've done it, I'd love to hear it. 
 4:53: Sure, sure, sure, Jay, like. 
 4:57: the specific example, like, like in the recent, like I worked with around the 6 to 7 members, as I told you earlier, like the team consisting of like 3 offshore engineers, 2 onshore, and 1 QA. 
 5:10: So basically my responsibility is like was not just to coordinate a task, it was like to make sure the team, that delivered the right functionality like with the, the expected quality. 
 5:24: like for example, like when, when we were like working on insurance data reconciliations, we had to like process incoming CSV files validating like validate the policy records against like Oracle and the SQL server and also like identify like the missing records. 
 5:43: duplicates and like the mismatch attributes. 
 5:46: So like I broke the work into the into the clear components behind the expected API behavior and validations rules and like made sure like the developers like understood the acceptance criteria before implementation so. 
 6:04: To hold the team accountable, I use like a few, some practical checkpoints like first, I, I make sure like each, each deliverable had the clear requirements and the, measurable acceptance criteria. 
 6:19: Second is like I reviewed the code and the API contracts rather than like relying only on the status updates. 
 6:27: After that, like, I walked on, like worked with the QA to like evaluate the real scenarios, including the missing records, malform input of files, duplicate submissions, and the database failures. 
 6:40: after that, like, if, deliverable did not meet the requirements, identify the specific gap that the developers agreed on, on like a corrective. 
 6:52: Action on the deadline and required the fix to pass testing before like accepting the work and like see if the same issue happened repeatedly or like a threatened delivery I escalated with the evidence and I, I, and the clear explanation of the impact and like for a project like yours, especially with 20 to 40 contractors, I like. 
 7:18: like, apply the same principles, but, make, make them more structured. 
 7:24: Also it established engineer standards, share the API contracts, automated quality gates, and clear ownership like for each, components. 
 7:34: Right, right. 
 7:35: Now, have you ever had an issue where, say you got a PR in and it wasn't, it clearly wasn't the standards that you set and because this particular like maybe contractor had a different approach or different idea, like, like how did you engage with that person and how did you get them back on track? 
 7:53: generally what I do, in this type of scenario, like, my approach is to address it directly, like, but first, understand, why the developers took the approach rather than like immediately rejecting the PR, like, for example, like, in an insurance data processing workflow, suppose like a developer submits a PR, OK. 
 8:15: So, like via the validation logic is embedded directly in the API controller instead of like being separated into the business business service layer, so. 
 8:27: It might be work for the immediate requirements, but like it creates problems for like unit testing, also like the reusability and, and maintaining the business rules as like requirements evolve. 
 8:40: So, in that situation like I first, discussed the implementation with the developers and understand their reasoning, then I'd like explain the, the architectural concern using the actual code and show like how separating the validation logic like into like we can say service like would make it easier to test and maintain also. 
 9:04: And I had also like referred to agreed coding standards and if like necessary provide like a small example to like the expected implementations. 
 9:15: And also I'd asked to the developers to refactor the PR and add unit test, covering scenarios also such as like the missing records, invalid imports, and once, once the, like the changes were made, I reviewed the updated PR and make sure like the implementation met the agreed standards like before approving it. 
 9:39: Right, cool. 
 9:40: Awesome. 
 9:40: Can you tell me about a feature or service or like a major piece of work that you own from end to end, like, what problem were you solving? 
 9:47: What did you personally own, and how did you know you were successful? 
 9:53: Basically, what I do like like. 
 9:58: One good example is basically, is the insurance data reconciliation platform like I worked at the Liberty Mutual. 
 10:05: So, the business problem was that the policy data was like coming from the upstream system as like a CSV files. 
 10:13: So, while like the corresponding records were like stored in Oracle and they're still server, so the operations team had to like, identify missing records, duplicates, and mismatch policy attribution doing those. 
 10:27: Like, comparisons manually was like time consuming and error prone. 
 10:32: So I, I, I, I own the backend processing work, including the data processing logic and also the database, integrations, API development, and the error handling. 
 10:43: So, here like I use the Python and the Pandas to normalize and compare the incoming data as well alchemy to access the databases and the fast API like to. 
 10:54: Expose the reconciliation functionality to the, to the rest end points and we use AWSS 3 to store incoming files and the generated results. 
 11:04: And also, like, one important design, decision I made was like to separate the file injections data, like the data normalizations, data with access, the business rule validation. 
 11:17: So that means if, if, if a business rules change, we could update the validation logic like, without rewriting the entire workflow and, I also like focus on handling the, real world failures like, like, if a file contained an invalid policy records, we need, we needed to report that as like a As a data quality issue without reading it as a like a a system failure or like unnecessarily stopping the processing of like other valid records and I, I added the appropriate error handling and the structure logging like to make those issues easier to investigate. 
 12:00: OK, cool, thanks. 
 12:02: Hey, so can you tell me about a time you had to work closely with QA DevOps product or other teams to deliver something like what made the collaboration work or or not? 
 12:15: for collaborations like, see, like, basically I work closely with like the developers also QA and other team members because the backend processing and the database integration and the API behavior like all had to work together correctly. 
 12:30: So one challenge was like making sure like we all agreed on what, constituted a valid record and like how expectations should be handled. 
 12:43: For example, like if, if a policy existed in the incoming file but was missing like from the, from the, from the database, that should be reported as like a business exception. 
 12:55: But if the database connection failed, so that was a technical failure and needed different handling, and I worked with QA to clarify these scenarios and make sure. 
 13:07: our test, covered missing records, duplicate policies, mismatch attributes, malform files, and the database failure, so. 
 13:15: on the development side, like I kept the API contracts and validation logic, consistent, so the front end and the downstream component, received the, like the predictable responses, and I also use the struggle, like the structured login to like make really easier to, investigate and, what, what basically made the collaboration work was. 
 13:39: Involving the QA only instead of like waiting until development was like like supposedly finished. 
 13:47: So we discussed the edge, edge case upfront agreed on the expected behavior also and resolved issues like together and when something did not work, we focus on identify the root cause rather than like just blaming another team. 
 14:06: Right, cool, awesome. 
 14:07: OK, so moving on to like a production issue or a defect that you helped resolve, can you tell me like what happened, what did you do, and what was the, what changed afterwards? 
 14:18: see. 
 14:21: like when, something is production issues or anything like, like in recently, one example from my insurance data processing work like was an issues like where the, the reconciliation workflow was not pro, producing the expected results like for some incoming policy files so. 
 14:40: The operation is like team noticed the differences between, between the CSV data and the records, returned from the databases. 
 14:49: So, after that, like I started, by checking the application logs and tracing the, processing flow from the, from the file injections to the data normalizations and the, the databases, database comparison. 
 15:03: And I wanted to determine whether the problem was caused by the source data, the transformation logic, or the database integration. 
 15:11: And I found that the differences like how certain field values like were represented like could cause the records that should have matched like to be the fla flagged as like the dispenses and I corrected the normalization logic so that the, so that the comparisons use consistent representations. 
 15:37: like, while making sure like we did not accidentally change meaningful, business data. 
 15:43: I, I did the test cases for like the affected scenarios including the, valid matches, the genuine mismatches and missing reports. 
 15:52: Then I like worked with the QA to, validate the fix against representative data before it like, release and in last. 
 16:01: the, the important part was that I did not just fix the immediate symptom, I also improved the test coverage and logging, so we could identify sim, similar issues like more easily in the future. 
 16:17: All right, cool, thanks for that. 
 16:19: so I got a couple more questions. 
 16:21: So how do you decide whether your work is ready for production? 
 16:28: for deciding my work is ready for production, like production readiness is not just like about whether the code works on my machine. 
 16:40: like I'll look at functionality testing, security, or like whether we can support the feature like, once it's deployed, like, for example, like, In insurance data processing workflow, like, before, releasing a change to policy reconciliation, I'd like first make sure the business rules are like correct and covered by the unit tests. 
 17:09: I, I'd like to validate the scenarios like missing records, mismatch attributes, malcon files, and the, the, the database connectivity failures. 
 17:17: Then I'd work with the QA to, run the integrations and the regression tests to confirm that the chain does not break, like existing functionality and. 
 17:29: from, from the engineering side, like I review the code, API contracts, data us impact, like logging, error handling, and the access controls and for like the, the AWS deployment side also verify the configurations, permissions, monitoring and rollback procedures like, So like we can recover easily if something goes wrong and last, finally, like I make, make, make sure like the deployment pipelines passes, the, the re relevant stakeholders are aligned and we have like a clear way to monitor the feature like after releases. 
 18:10: So, they like my, my rule is simple like the feature must meet its acceptance criteria. 
 18:16: Handle the expected failure scenarios, protect sensitive data, and be observable and recoverable in productions. 
 18:24: Like if any, any critical area is unverified, I would not consider it ready to release. 
 18:30: All right, cool. 
 18:31: And one quick follow up. 
 18:32: So speaking of all that, so what do you expect to be in place before your code shifts? 
 18:40: What I expect. 
 18:44: before, like, my coding shift, I expect a few things like to be the place. 
 18:48: Like, first is the code review should be completed, the acceptance criteria should be met, and the unit and integration test should pass. 
 18:58: QA should like also validate the, the happy path as cases and the failure scenarioism. 
 19:04: Also, I make sure I want to make sure the code is like secure and maintainable. 
 19:10: And the, the CICD pipeline should pass all required quality checks and the deployment configurations, monitoring, logging, callback, like the rollback plan should be ready. 
 19:25: Cool, what questions do you have for me? 
 19:30: I don't have too much questions like. 
 19:33: Like one question is, like, since you are like, building this top of platforms like from the ground up, what, what would you like, consider the biggest technical priority for the person, joining this role in the 1st 2 to 3 months, like would it be establishing, the core architectures, getting the AI power document processing workflow, working or leading the delivery partner? 
 19:59: So there's a lot, right? 
 20:01: The biggest risk areas we have is in rating engine. 
 20:05: We don't have one and we need to build one from scratch, and that's required for this July deliverable. 
 20:10: So like the requirements aren't even clear from products. 
 20:13: So like getting on top of that, it's gonna be really critical. 
 20:18: also, like, and I think I mentioned this too was the unstructured large files that come in and we have to solve that problem. 
 20:26: Like, full stop. 
 20:26: Like we can do a whole bunch of other stuff. 
 20:28: There's a lot of low hanging fruit that we can go and tackle, but those two things are the biggest risk areas that we have that we need to go and figure out. 
 20:36: Everything else I think is pretty clear what we need to do. 
 20:40: so like building the orchestration layer for the agents, you know, building. 
 20:44: Your service layer and graph on top of it, the bronze, silver, gold, and then the applications on top, like, all of that is very clear. 
 20:51: It's those two areas that I think are the biggest risks that we need help with. 
 20:55: So I don't know if you, you, you've obviously had experience in stop loss. 
 20:58: I don't know if you have experience with, you know, writing any code for rating engines or anything like that, but like that is definitely something that we need, we can cover for sure. 
 21:08: But what else? 
 21:10: Yeah, like, absolutely, and like from the newer side, like I worked on the implementing the back end business logic data processing, and I'm comfortable like getting hands on the code rather than just, defining the architectures. 
 21:23: Right, right, yeah, what else? 
 21:27: I, I don't have any questions right. 
 21:30: All right, cool. 
 21:31: Hey, well, thanks for your time. 
 21:32: I really appreciate it. 
 21:33: Thank you. 
 21:33: Thank you, Jay. 
 21:34: Bye. 
