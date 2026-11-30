0:00: Hello, am I audible? 
 0:02: Yeah, hi, hi. 
 0:05: Yes, you are audible. 
 0:06: Good morning. 
 0:07: Yeah, good morning. 
 0:08: So how's your day going? 
 0:11: They all good. 
 0:13: It was a busy day. 
 0:16: OK, yeah, Yeah, I think the other terminal. 
 0:22: OK, let me start recording. 
 0:42: We have the recording started. 
 0:45: is that so you can tell us about your experience in, artificial intelligence or machine learning model the system that you have left. 
 0:54: OK, so, like my name is, like, as you know, Aditya, and I have like around 10 years of experience in the software development family focused on the Python, full stack application development, also the PPIs, microservices, and cloud-based solutions. 
 1:09: So, in the AIM like machine learning space, I have been focusing on building a grad-based solution for an enterprise healthcare information, right? 
 1:19: So, here, the main objective is to like allow users to ask questions in natural language and get answers based on the approved internal documents rather than like relying on the elements general knowledge. 
 1:33: So, let, let me give them, let me explain the workflow with a practical example. 
 1:38: Like, suppose a healthcare employee wants to know the, like, the procedure for like handling a particular internal policy. 
 1:46: So, instead of manually searching through multiple previous documents, they can ask a question through the like application and receive an answer based on the relevant documentation. 
 1:57: So, the workflow starts with like document injection. 
 2:01: So what we do like we take documents in formats like the PDF, HTML, and dotMD, the markdown file, and also then we extract the text and clean it and split it like into the smaller chunks, like meaningful chunks. 
 2:16: And the like chunk size and over like overlap are like important because we want to preserve enough context for like accurate retrieval, right? 
 2:26: Next, what we do like we generate embeddings for those chunks and store them in our like vector database, such as like the, the PC vector, right? 
 2:35: So, when a user submits a question, we generate an embedding for the query and perform a similarity search to retrieve the most relevant document chunks. 
 2:45: Then we pass those chunks along with the like original question to the LLL through like through a structured form. 
 2:54: Then the model generates an answer grounded in the like retrieved information. 
 2:59: I believe it's like source references. 
 3:02: So, and also from the Python back inside the application exposes rest APIs to manage the like question and answer workflow. 
 3:10: So, I, I use the fast API for the API layer and la chain to like orchestrate retrieval and LLM calls. 
 3:18: And also I use posting a SQL with PG vector and vector storage. 
 3:23: And, like, I also handle input validation, exception handling, and logging and response formatting. 
 3:32: So, because like this is a healthcare use cases, so access control is like particularly important for us. 
 3:39: Before retrieving documents, the system needs to like enforce the, the user's permission so that the information from restricted documents cannot leak into the response. 
 3:49: So, these are like, my experience in the lunch and anxiety and MLO side. 
 3:54: So I also emphasize the rat improves grounding but like doesn't eliminate, the hallucinations. 
 4:02: So like evolution and source are like appropriate and safe grounds. 
 4:07: So yeah, this is my experience with practice solutions that I have been. 
 4:14: OK, so may I know the AI, models that you have used in your projects? 
 4:20: Yeah, so, so currently we are using, cloud, like, and the genuine and rags this like the models we are using the cloud, the, we are also using OpenAI and, also like co-pilot was also there. 
 4:36: So these models are like, choice depends based on the use cases and response quality. 
 4:45: OK, so you mentioned about, the branch and the agent. 
 4:51: So is your system a single agent or is it a multi-agent? 
 4:58: basically, the sim, like in the ragva flow, like. 
 5:02: I was like, I was just studying like, I would consider it family a single agent or like more activity or retrieval augmented pipeline rather than like a multi-agent system. 
 5:13: The reason is like, the reason is that the main workflow is straightforward. 
 5:17: So when a user asks a question, the Python back and receives it and it it retrieves the relevant document chunks from the vector database right and passes the retrieved context to the LLM to generate an answer. 
 5:30: So Lanchin helps orchestrate those steps, but using Lanchin doesn't like automatically make the application an agent. 
 5:39: So a true agent-based system would give the LLM the ability to like decide which tools to like use and what steps to take. 
 5:48: if I give you an example, like, suppose a healthcare information assistant, like in a healthcare information assistant, an agent like might decide whether it needs to search internal policy documents. 
 6:00: it should retrieve the approved procedural information or call another authorized service to answer a question. 
 6:07: And, like, as you said, in a multi-agent, like in a multi-agent architecture, we could separate, like we could separate an agent. 
 6:16: Like between retrieval agent and a document analysis agent and also in a response variation agent with an orchestrator coordinating them all. 
 6:26: So, like rag is a like retrieval architecture while single agent and multi-agent describe like how reason and task execution are like organized. 
 6:35: So I'm using a single agent task. 
 6:43: OK, OK, can you explain the concept of token. 
 6:56: could you please come again? 
 6:59: The concept of token token, OK, OK. 
 7:02: Oh yeah. 
 7:03: So, see, basically, in the context of LLM, a token is like I can say a small unit of text that a language that a language model process, right? 
 7:13: So a token can be a complete. 
 7:15: Void part of like a word, punctuation or like sometimes maybe a number. 
 7:21: So, for example, like if I send the sentence like like like I am building a rack system, right? 
 7:27: So the model breaks that sentence into tokens before processing it. 
 7:31: And the exact number of tokens depends on like, on the tokenizer used by the model. 
 7:37: So, in my Python-based rack workflow, tokens are like really important in three main areas. 
 7:43: Like, first, like when processing documents, I need to split the text into chunks that fit within the model's context window. 
 7:52: And secondly, when constructing the prompt, I need to like I need to account for the system instructions, the user's question and the retrieve documentch together. 
 8:03: And the third one is like, the third one is like tokens directly affect API cost and response latency. 
 8:10: Because many, many LMs like provides charge based on input and output token usage. 
 8:16: So, this, like One of the key point is that the tokens are like the units are often LLM processes and managing them properly helps to like helps us to improve the cost efficiently and response time and also the quality of rag-based answers. 
 8:34: Yeah. 
 8:39: OK. 
 8:43: So, how context is different from broken? 
 8:49: context is like. 
 8:51: Tokens and context are like related but they are not the same thing like as I said, a token is a small unit of text that the LLM process. 
 9:00: Whereas like context is the information available to the model when it generates a response. 
 9:05: So the context is made of the made of like made up of tokens I can say like let me explain with a practical example from a rack system, right? 
 9:16: So, suppose our user asks like what is the hospital's procedure for handling patient information, right? 
 9:23: So, the user's question is converted into tokens. 
 9:26: Then our system retrieves relevant sections from internal documents and adds them to the prompt along with the system instructions. 
 9:36: Now, the complete context includes the instructions, the user's questions, and the retrieved documentations. 
 9:42: All of the, like, all of that consumes tokens. 
 9:46: For example, like, like if the model has a context window of like, like, let's say 32,000 tokens or 40,000 tokens. 
 9:55: So the instructions, and conversation and also history user question and receive documents must fit within that limit along with any space result for the generated response, according to the model's limit. 
 10:10: And In a, in a real rag application, if I retrieve too many documents chunks, the context can become like unnecessarily large. 
 10:19: So that increases cost and efficiency and also latency and can make it harder for the model to focus on the most relevant, relevant information. 
 10:30: So I tune the chunk size and number of retrieved results to provide like enough information without overwhelming the prompt. 
 10:47: OK, yeah, I think, I'm done with the questions, yeah. 
 10:53: Thank you, we will share our feedback. 
 10:56: OK, sure. 
 11:00: Anything else, or? 
 11:04: no, yeah, we can close it. 
 11:07: Yeah, thank you. 
 11:07: Have a great day. 
 11:09: Thank you. 
 11:11: OK. 
