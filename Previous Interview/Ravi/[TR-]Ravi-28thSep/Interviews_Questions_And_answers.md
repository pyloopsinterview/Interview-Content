Ashu sir, Questions Kamal asked in the interview
 
Background / Experience
Could you introduce yourself and tell me about your roles, responsibilities, and projects?
What is your current work situation and what type of work have you done?
What was the environment in which you worked, particularly the cloud platform?
Data Sources & Ingestion
You have different types of data sources. How were you ingesting the data?
For an Oracle source, what exactly were you using to ingest the data?
For an API source, what was your ingestion platform?
You mentioned Snowflake. Were you still using AWS, or were you using Snowflake's ingestion tools?
Where were you running your PySpark data pipelines?
PySpark / Data Engineering
What challenges did you face with PySpark?
You have written PySpark pipelines in almost all your projects—what were some of the specific challenges you encountered?
If there is a data-quality issue and the row count doesn't match, what would you do next?
You used the word "idempotent." What does that mean?
If data isn't reaching the destination as expected—for example, Oracle to Snowflake—walk me through step-by-step how you would troubleshoot it.
Architecture
Can you tell me about different types of architectures you've seen over your career?
Pick one project, such as Aflac, Providence, or Progressive, and walk me through its architecture end-to-end.
Was that environment cloud-based or on-premise?
What were the main source systems?
How were you bringing data from those source systems into the environment?
Data Modeling / Star Schema
If you had to design a star schema, how would you approach it?
Given sales, customer, and product tables, how would you design the star schema?
What questions would you ask before finalizing the data model?
Can one transaction contain multiple products?
If a transaction has multiple products, how would you capture those products in the fact table?
Would having multiple products per transaction change your design?
Have you worked in an environment where product or customer attributes needed to maintain historical changes?
How would you design that?
Database / ETL
What is the significance of a unique key in a table?
Think about it specifically from an ETL-load perspective—how would a unique key help?
How did you design delta/incremental processes?
If you're picking up data from Oracle, how did you identify delta changes?
What if there is no updated_at column?
If there is no updated_at, what are you comparing against?
If you only have an ID, how would you identify records that were changed rather than newly inserted?
Assessment / ATM Questions
Do you remember the ATM problem you solved?
Where would you like to start when walking through your solution?
How does the code execute? Which part executes first?
What was the need to implement a transition table?
Can you walk me through the ATM class and this section of the code?
What is happening inside the next() method?
What is happening in the bottom/main section of the code?
How does the input flow through the program and eventually produce the output?
What Kamal explained about the role
He described the position as a mix of three areas:
Approximately 70–75% Data Engineering
Building and supporting data pipelines
PySpark/Python work
Working with different data sources
Cloud/data-platform work
Data engineering fundamentals are the primary focus
Approximately 25% Database Administration
Database-related responsibilities
The team does not necessarily expect expertise in every DBA technology
Strong fundamentals and willingness to learn are important
Approximately 10% Reporting / Analytics
Power BI
Tableau
Dashboarding and reporting
Your existing reporting experience is considered useful
He specifically emphasized that Python fundamentals and overall data-engineering skills are the main focus. He also said they don't expect candidates to know every tool as long as the fundamentals are strong and the person can learn new technologies.
Overall role expectation
The position is essentially a Data Engineering-heavy role with DBA and reporting responsibilities alongside it. Kamal's technical discussion focused heavily on whether you could explain your actual pipeline architecture, ingestion methods, PySpark processing, incremental/delta loading, troubleshooting, data modeling, and database concepts in depth.
 