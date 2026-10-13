How are you doing? 
 0:06: You're on mute. 
 0:10: I'm sorry, I was, I gave you the reply like, meanwhile I wasn't like realizing that I'm on mute. 
 0:18: So yeah, how is your day going? 
 0:20: It's good. 
 0:20: So it's just a start of the day. 
 0:25: Yeah, mine is doing good too. 
 0:28: Perfect, perfect. 
 0:31: Good, so, like, our, like account manager will be here. 
 0:35: His name is, Greg Peterson. 
 0:38: So, like, It will be a kind of a screening call like we yesterday had and after that like. 
 0:47: I think they will be scheduling your interview as well, so try to be more relevant to like you, had been yesterday, OK? 
 0:55: So that's pretty much of it, and, let me connect with actually and, you know, tell them like, when I will be here, OK. 
 1:06: Yeah, like, they're here as well. 
 1:09: Hey, hi. 
 1:11: Hey guys. 
 1:13: Good morning. 
 1:13: Good morning. 
 1:15: Good morning. 
 1:17: Thanks for, for doing this on, on Teams. 
 1:21: and, and, I, I will try not to keep you long. 
 1:26: so I, I guess, at first I wanted to ask like, did you guys do like the, the screening questions? 
 1:34: Yeah, the other day, yesterday or the other day, yeah, yeah, I have done, yes, yes, OK. 
 1:40: What, what, what did you think of those? 
 1:45: you're asking for me? 
 1:47: Yeah, what did you think of the screening questions? 
 1:51: Like, yeah, like we went through several questions around like Python, 5 Spark, and also the data engineering and also the SQL and like how I'm pretty much comfortable with like these, the roles and responsibilities that I. 
 2:04: I heard and I read about it and also like questions from like Data Skew and Spark and optimization large ones and also like Python data pipelines and concepts like generators and list. 
 2:17: So yeah, these are the questions that I was asked, yeah. 
 2:22: OK, cool. 
 2:22: And then, From what you saw in the job description, like, how do you think, how do you think it fits? 
 2:31: Yeah, I, I've gone through the job description and I think like it's a very strong fit with my background. 
 2:37: Like, the core requirement, I think like the job description line up closely like what I'm doing in my recent company. 
 2:44: Like it is heavily focused on the Python, PySpark, SQL and data engineering, and also the AWS that I'm like heavily involved in, and the API development and also the CICD pipeline. 
 2:56: And also like on the AWS side, like I have experienced with the ECS, lambda, SNS and the Dynamo DV and including the Python APIs on ECS and like supporting event-driven processing. 
 3:09: So, yeah, I also noticed the requirement around GitHub co-pilot that I'm using heavily till now like it is, which is like something I have like, done so far like recent, in my recent development workflow. 
 3:22: So yeah, I would say like this question igns very well with me. 
 3:27: And then, what's your current situation now, like, my, contract has been ended, like previous Friday, and currently I'm an immediate joiner. 
 3:43: OK. 
 3:44: OK. 
 3:44: I'm sorry, sorry to hear that because it looks like you were there for a while. 
 3:49: Mhm Oh, I said sorry to hear that, that you're ending ended. 
 3:56: Looks like you were there for a while. 
 3:57: How long were you there? 
 3:59: It's like 2, 2.5, 3 years. 
 4:02: yeah, with Covill, Lakeland Hospital, like I was from, 2023. 
 4:09: OK, when did you wrap up? 
 4:11: like, I wrapped up, previous Friday. 
 4:15: OK, now like, with, with regards to like the your Python, you know, high spark work that you've been doing, Like when, when you created, like, you know, pipelines. 
 4:30: I guess maybe better ways like, did you create pipelines and like reusable components? 
 4:35: Yeah, yeah, I created the pipelines and the components, how did you do that? 
 4:42: Like, in my coral, health project, like, I can say like we had data coming from, multiple healthcare source systems. 
 4:50: So, like, I work with a common pipeline structure for the injection and the validation, the transformation, and also business rules and the loading. 
 4:59: So, here like, the common functionalities like, things like logging error and the configuration, the validation, and also the processing patterns. 
 5:10: So it was Was kept reusable while the data set specific information was like handled through configuration and the transformation rules. 
 5:19: So like in my project, like if two healthcare data sets had different schemas but both required like similar processing, so we could reuse the same Python, same PySpark framework and provide the appropriate source and target and column mappings and also the business rules rather than like duplicating the entire pipeline. 
 5:40: And I also created like reusable transformation logic for things like handling null values and standardizing fields, and also I can say removing duplicates and applying the data quality checks. 
 5:54: And the benefit was that like when a new data set needed to be onboarded we didn't have to like start from scratch like we could reuse the existing pipeline and like we and also like data set specific configurations and transformations so yeah like I have definitely worked with reusable Python and PySpark pipeline. 
 6:14: OK, and how about like, so in creating the pipelines or, or the, or the reasonable components. 
 6:21: Like, were, were, were you creating those from scratch or were you using like an enabler like within say data break, Snowflake, GCP? 
 6:29: OK, like, I can say like it was a combination like, but for the like 4 reusable components we built them ourselves rather than like relying completely on the external framework. 
 6:41: Like we started with the common requirements, we had to cross the pipelines and created reusable Python and Pipe Spark modules around those. 
 6:50: Like, see, we have common functionality for the reading the source data and the schema validation, the data quality checks, and also the transformation. 
 7:01: So we did use the capabilities provided by PiSpark and the AWS platform as the underlying enablers, but the pipeline. 
 7:08: Time framework and business specific processing logic like we're developed by our team so that approach worked well because like when a new healthcare data set came in our system like we could reuse the existing component and only implement the data set specific transformational business rules so yeah. 
 7:27: OK. 
 7:28: And, and then, yeah, and the reason why I ask is I, I wanna make sure you feel comfortable with that because, That's what they're doing and that's what they are going to from a In, in an interview, that's what you're gonna be, gonna be asked. 
 7:49: And I, I just, you know, kind of want you to know what you're getting into and just, and just, just to make sure you feel comfortable with that, and, and, and, and confident, I guess is probably, yeah, I'm very comfortable with what to say. 
 8:04: OK, so, hey, and I'm not gonna go through all the different questions that you guys already went through, but I was just gonna ask you a couple that I'm asking, you know, like the, the various candidates. 
 8:15: So, like, what, what are, what are the key things you consider when building Pie spark pipelines in containers on Kubernetes or OpenShift? 
 8:24: OK, for building PySpark, like, see, like when I'm building a Python PySpark, like I focus mainly on making them reliable and reusable and also easy to troubleshoot. 
 8:36: So first, like, I look at the source data and define the schema, and I define the schema clearly, including the data types, the level fields, and any expected data quality rules. 
 8:49: then, like, I break the pipeline into modular components for injection, validation, and also transformation and the business logic. 
 8:58: So I also pay attention to the performance because like we may be processing large volume of healthcare data. 
 9:05: So I try to avoid unnecessary shuffle, use appropriate joints and freezer and also the data and select only the columns we actually need. 
 9:15: So in this like data quality is another important part like. 
 9:20: I include checks for duplicate, nulls and invalid formats and also for the unexpected schema changes along with the proper logging and error changes. 
 9:30: So finally, I make sure the transformations are like tested and reusable and I validate the output against expected result before deploying it through the CICD pipeline. 
 9:42: So like this is the approach that I follow for creating the pipeline. 
 9:50: scale of it, now if you're, if you're interested, we definitely like to send your resume over, and, does this sound like something that you'd be interested in? 
 10:00: Yeah, I'm pretty interested. 
 10:03: OK, so we'll, we'll submit your resume. 
 10:07: Technically they are giving us feedback within about 48 hours, you know, maybe 72 hours, and. 
 10:15: And then, and we'll definitely do everything we can to try to get you an interview, OK, once we do get an interview, then I'll get back on with you and, and just prep you a bit for whatever, whatever I can do to, to hopefully make it go, you know, make it go be more successful for you. 
 10:33: But, and any questions for me? 
 10:35: Yeah, like, not yet. 
 10:37: Like I, it, I really appreciate you helping me through the process and, preparing me for the interview, I can say. 
 10:43: Like I'll keep an eye out for the update over the next couple of days. 
 10:47: And like, yeah, thanks for your time. 
 10:50: Have a great day. 
 10:51: Yeah, you too. 
 10:52: Bye-bye. 
 10:53: Bye bye. 
