0:00: To the account manager for for the client. 
 0:02: So, we'll have, we'll have everything taken care of while he's out, but really just wanted to connect, go over the opportunity, make sure there weren't any questions, make sure I have all the information I need and, and kind of go from there in terms of next steps. 
 0:15: So, before I get started, do you have any questions for me right now? 
 0:20: No, no questions. 
 0:21: I mean, we're good to go. 
 0:23: OK, Open CV and, and Pot Pie Autou, can you walk me through a production automation that you personally built using Python Open CV and Pi Auto GUI? 
 0:34: Like what was the business process and how did the automation work from beginning to end? 
 0:39: Yeah, so, yeah, if I talk about like helping about open CV and PGI, so, like I've worked on, I have worked on like intelligence automation for healthcare document processing workflows and part of, particularly like where information had to be like retrieved from documents and entered and validated through like enterprise application. 
 1:05: So one of the automation scenarios like I was, like I use the Python as my main programming language, Open CB for image processing, and like visual element identity like image processing, and I use that for visual element identification and after that like we use the P Auto GOI for the desktop interaction, desktop interaction and Like, the workflow started with Python initiating the automation and checking whether the target application was available or not. 
 1:36: And once the application was ready, then Py out GI. 
 1:40: was like used to navigate through the screens and click buttons and like enter information, like interact with the required fields, and after that like the important part was making the automation reliable like instead of like depending on the entirely fixed screen coordinates, I, I used like image-based identification techniques like with OCD for, for like. 
 2:06: let's say like, we, we could capture a screenshot and, like locate a particular button or visual element like using the template matching and identify its position on the screen. 
 2:19: And once the, confidence score was like above the configured threshold. 
 2:24: Then P like could move to that location and perform the required action from there and we also use like image processing techniques such as resizing, gray scale conversion, and, also like, like threshold thresholding to improve visual matching under like different screen conditions and I have also implemented like, error handling, validation, checkpoints. 
 2:52: And, and like, retrial mechanisms. 
 2:54: So and then, like the workflow, we validated that executed operation and completed the captured, and like, captured the execution status for traceability. 
 3:06: So yeah, that's the exact work I have done using both of them, the CV and power. 
 3:11: That is very helpful. 
 3:12: Thank you. 
 3:13: from a citric standpoint, and you're, are you actively employed at Elephants right now? 
 3:19: right now, like, my, my, contract is already over. 
 3:24: Like my project is over. 
 3:25: I thought, OK, I, that's what I was asking. 
 3:27: I just wanted to make sure, at elements, you, you mentioned automating applications running through Citrix. 
 3:33: How did you identify buttons and fields when you couldn't access the DOM or, or underlying applications? 
 3:39: Yeah, so like in that case I would say like. 
 3:43: If, in that scenario, like I, I relied primarily on the image-based recognition rather than like DOM-based identification because Citrix application run in a like remote desktop environment and we always like. 
 3:57: Like we always have access to the underlying application structure. 
 4:01: So I use Python and Python with like Open CV to capture and analyze the screenshot of the remote desktop and for identifying buttons and fields, I used like template matching because I maintained reference images of important UI elements such as buttons, icons, input fields, compared them like against the current screen. 
 4:24: And open CV functionality like helps identify the location of these elements and like and calculate the confidence score. 
 4:33: Once the like once the match score match cross the configured threshold as I told, like I used P A GOI to move the mouse to identify coordinates and perform the required click and keyboard actions. 
 4:48: Got it. 
 4:49: From an RCM perspective, which specific revenue cycle workflows have you automated? 
 4:54: Yeah, so, like, for that purpose, like for RCM perspective, I would say like, I have worked with the workflows involving claim documentation, information extraction, data validation, and also on the retrieving the relevant information from like healthcare documents. 
 5:13: So let's say like how about things like billing or payments, anything there billing and payments, yeah, like I go on. 
 5:24: Python ownership-wise, it sounds like this is the case, but I want to confirm, were you, were you the one personally writing those Python automation frameworks or were you more so leading other developers? 
 5:36: let's say like it's, it's a mix of both like, can you break that down and like roughly what percentage of your recent work was hands-on Python development versus versus mentoring. 
 5:46: Yeah. 
 5:47: If I like, I would say like 70 to 80% of my recent work has like Hands-on development and like including like that's all I was looking for. 
 5:58: That's perfect. 
 6:00: I just wanted to make sure they, they just because they're not, I mean they're not a massive organization, right like this, this individual that they're bringing in at the senior level, like yes, they need them to understand architecture to a standpoint, but like they also need them to roll up their sleeves and do some of the coding. 
 6:15: So, perfect when. 
 6:19: Perfect. 
 6:23: Have you led automation projects from initial requirements for production? 
 6:28: Yeah, basically I'm a part of it. 
 6:30: Like I'm not the full lead there, so that's how, like, I'm a, I'm, I'm working under the lead, for, for the team. 
 6:38: I have a team under me, and that's how, like, once the requirement was clear from the architect and like from the, like business holders. 
 6:48: So from there, like I worked with the lead, which, worked with me and yeah. 
 6:54: So I have you located in New Jersey. 
 6:57: Is that correct? 
 6:59: Perfect, and you were a green card holder? 
 7:01: Exactly, yeah. 
 7:02: Perfect. 
 7:03: Compensation we've already taken care of. 
 7:06: availability immediately. 
 7:08: Yeah, yeah. 
 7:11: Perfect, perfect. 
 7:12: that's all the questions that I have. 
 7:14: I'll go into a little bit about the role. 
 7:17: are you familiar with, with, did John share the client name with you? 
 7:22: Sorry, no. 
 7:23: Did, did John share the client name with you yesterday or two days ago whenever you guys talked? 
 7:28: No, like, OK, no, I didn't. 
 7:30: So, so the, so the opportunity we're working on is, is with a healthcare technology company called Jewelry AI. 
 7:38: they specialize in automating revenue cycle management processes for healthcare organizations, and they're currently expanding their engineering team pretty significantly, Emil, and the reason for that is, well, let me get into that in a second. 
 7:52: We initially kicked off. 
 7:53: 6 openings, 2 senior software engineers and 4 level 2 positions with the potential, for additional hiring as they do continue growing. 
 8:02: What's interesting about their environment is that they're doing a lot of automation within Epic, which is one of the major EMRs, obviously. 
 8:10: the challenge is, is that they can't directly integrate with Epic through traditional API. 
 8:14: So instead their engineers build Python-based automation solutions, that interact with the application visually, I mean, obviously often through Citrix. 
 8:25: which is a lot of what we've been talking about, that, that's where the technologies like Open CD, Pioom, UI, OCR, selenium come into play, right? 
 8:33: Like they're building automations that can recognize elements on a screen, navigate workflows, extract information, and complete tasks that would otherwise require manual intervention. 
 8:43: these aren't just simple scripts, right? 
 8:45: Like they're looking for engineers who can build reliable production grade solutions that account for changing interfaces, loading times, errors, exceptions, all that good stuff from the senior position specifically, they're looking for someone who can take ownership of an automation project from beginning to end, right? 
 9:02: Like that includes understanding the business process, designing the solution, writing the Python code, troubleshooting production issues, and then helping mentor some of the more junior engineers. 
 9:13: they really want someone who's a strong software engineer first rather than somebody whose background is primarily working with like commercial RPA platforms like UA UI Path or automation anywhere, right? 
 9:25: healthcare revenue cycle is, is a big plus, especially if you've worked with claims, billing denials, or payment workflows. 
 9:31: it is a fully remote position within the United States. 
 9:33: They're ideally looking for someone who can align with their, they're in central time zone hours. 
 9:39: they're primarily considering a contract a higher arrangement, although we've discussed some flexibility just depending on the candidate, so they are expecting that after 6 months you will convert to a full-time employee. 
 9:51: ultimately, they're looking for someone who can come and contribute immediately and help them scale their automation capabilities. 
 9:57: and the reason that these came open, Emil, is because they are, they have an increased, customer workload that they're bringing in. 
 10:05: they brought in some new customers and they need the engineering capacity to kind of keep up. 
 10:10: So, that's the gist of the job. 
 10:12: Do you have any questions for me? 
 10:14: And, and if not, I'm, I'm comfortable getting you submitted as long as you're interested. 
 10:19: I would say like first of all, that everything you have explained that totally makes sense and the environment you have described like that totally aligns with my, like closely, very closely alignment with my kind of Python automation and healthcare document processing experience. 
 10:35: And of course, like I have experience on those, so yeah, I'm good to go. 
 10:39: like, yeah, I don't have any further questions on that. 
 10:42: Awesome. 
 10:42: So if I need any, if I have any questions regarding skill set, obviously I'll reach out to you. 
 10:47: If I have any questions regarding like logistical things, I'll reach out to your firm. 
 10:52: we're on the same page there, so we should be pretty set. 
 10:56: I have a couple of other video calls to finish up this afternoon, and then my plan, Emil, is to get you sent over, before the end of the day if I can. 
 11:04: The only thing I'll need from you, is two supervisory references that I can speak to on your behalf. 
 11:10: Is that something you're comfortable providing? 
 11:13: Sure, sure, I will provide that. 
 11:15: Awesome. 
 11:15: Well, other than that, I, I, I'm good to go. 
 11:17: I got good notes down here for this call, so I'll get all these pulled together. 
 11:20: I'll get, some summary of qualifications pulled together. 
 11:24: I have your most updated resume, I believe. 
 11:26: Let me double check before I let you off. 
 11:28: So. 
 11:30: So, I just need to ask one simple thing. 
 11:34: yeah, like, may I know like how many rounds are going to be there for this? 
 11:38: Yeah, so it, it should be a one and done. 
 11:42: the only reason they would need more than one is if one of the leaders doesn't have the ability to join the, the initial call. 
 11:50: if he can't, then it would move to two rounds. 
 11:53: So either 1 or 2, it'll be quick. 
 11:54: They, they need these people as soon as possible. 
 11:57: I mean, like yesterday, sure. 
 12:00: So cool. 
 12:01: Does that answer all your questions? 
 12:03: Absolutely, yeah, awesome. 
 12:05: Are you in any other interviews right now, Neil? 
 12:07: No, no, nothing like that. 
 12:10: Will you just keep me updated if that changes? 
 12:12: Sure, sure, perfect. 
 12:14: Awesome. 
 12:15: Well, I'll work. 
 12:15: I'll get working on this on my end. 
 12:17: If I have any questions. 
 12:18: Like I said, I'll, I'll reach out, and then from there I'll, I'll keep you updated on what we get in terms of feedback and next steps and all that good jazz. 
 12:25: Absolutely, yeah, awesome. 
 12:27: Well, thank you for your time. 
 12:29: Yeah, thanks, thanks. 
 12:30: Thanks. 
 12:31: Have a nice day. 
 12:32: Bye bye. 
