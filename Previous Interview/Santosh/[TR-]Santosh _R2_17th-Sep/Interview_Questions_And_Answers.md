Vicky  Meena
Devashish Dandpat Sir please share the interview question❓
These are the questions I captured from your R2 technical/validation interview on September 17, 2026, in the order the discussion progressed. I’ve consolidated follow-up questions where they were clearly part of the same topic, while keeping the actual intent of what the interviewers asked.
 
1. How much experience do you have with Twilio?
 
 
2. Can you introduce yourself and explain your background and experience?
 
 
3. How did your first-round interview go? What was discussed in that call?
 
 
4. Throughout your career, have you mostly worked as a consultant/contractor, or have you worked as a full-time employee as well?
 
 
5. In the Dynamics applications you have worked on, was Dataverse generally the primary data source, or did you use other data sources as well?
 
 
6. If you need to take a snapshot or extract/document the complete Dataverse data model, how would you do that?
 
 
7. Have you used XrmToolBox/Excel-type tooling for extracting or analyzing Dynamics 365 metadata?
 
 
8. Which area are you most comfortable with—Dynamics 365/Model-Driven Apps, Canvas Apps, or other Power Platform technologies?
 
 
9. What are the three fundamental differences between a Canvas App and a Model-Driven App?
 
 
10. Have you worked with Microsoft Copilot Studio?
 
 
11. Have you actually created agents using the Microsoft Copilot Studio interface?
 
 
12. Have you worked with automated cloud flows in Power Automate? Can you explain your experience?
 
 
13. If you use Power Automate to retrieve a very large number of Dataverse records, what restrictions or limitations do you have, and how do you handle them?
 
 
14. How much experience do you have with Customer Insights – Journeys? On how many projects have you worked with it?
 
 
15. Can you explain one Customer Insights – Journeys use case that you implemented and the challenges you faced?
 
 
16. When you say Customer Insights is used for “orchestration,” what exactly do you mean by orchestration?
 
 
17. Why did you integrate Twilio with Customer Insights – Journeys?
 
 
18. If Customer Insights already provides internal/native messaging capabilities, why was Twilio required?
 
 
19. When would you choose a segment-based journey versus a trigger-based journey?
 
 
20. Is segment-based versus trigger-based basically the same thing as outbound marketing versus real-time marketing?
 
 
21. Is it fair to say that trigger-based journeys are mostly associated with real-time journeys, while the earlier outbound approach was primarily segment-based?
 
 
22. At a high level, how would you integrate a custom messaging channel such as Twilio with Customer Insights – Journeys, starting from the first step?
 
 
23. When you say “create a custom channel,” how exactly do you create that custom channel? Where do you start?
 
 
24. What is the first place you would go in the Microsoft/Dataverse environment to start building the custom-channel components?
 
 
25. Can you explain the complete end-to-end communication flow from Customer Insights to Twilio to the customer and then back again?
 
 
26. How do you receive and process delivery status, read status, and customer interactions from Twilio?
 
 
27. What exactly is the role of the Azure Function in the Customer Insights–Twilio integration?
 
 
28. How do Twilio delivery metrics or delivery-status callbacks eventually get reflected back into Customer Insights – Journeys?
 
 
29. Hands-on use case: Whenever a new Lead is created, send the Lead a personalized welcome email. If the Lead does not open the email within two days, send a follow-up email. How would you design this in Customer Insights – Journeys?
 
 
30. You have been with Vanguard since around 2022. During that period, did you primarily work with Dynamics 365 CE, F&O, or other Dynamics products?
 
 
31. From a business perspective, Vanguard is a financial-services organization. What actual business scenario were you implementing there using Dynamics 365?
 
 
32. What specific Customer Insights/Dynamics use case did you implement at Vanguard?
 
 
33. Was your Vanguard implementation essentially a Dynamics 365 Customer Service use case?
 
 
34. Were the customers in that scenario business customers or retail/individual customers?
 
 
35. Were these prepaid customers, or what type of customers were they?
 
 
36. What were the main criteria used to identify/select customers for this particular onboarding or engagement service?
 
 
37. How did you determine whether a particular Vanguard customer was eligible for that service or journey?
 
 
38. There must have been some criteria for a customer to enter the onboarding process. What exactly were those onboarding criteria?
 
 
39. How did the customer actually interact with the Dynamics 365 system during the onboarding process?
 
 
40. How many steps/stages were there in the onboarding process?
 
 
41. When you joined Vanguard, was this onboarding project already in place, or were you involved from the beginning?
 
 
42. Are you talking about the general Vanguard Dynamics team or specifically the onboarding team/workstream?
 
 
43. How many people were involved specifically in the onboarding workstream?
 
 
44. How long did the onboarding implementation/process take?
 
 
45. Was Customer Insights also being used to reach out to customers who became stuck between different steps of the onboarding journey?
 
 
46. If the purpose was to identify and contact customers who were stuck between onboarding steps, why were around eight people involved? / What were those eight people doing?
 
 
47. What exactly was your role and responsibility in that onboarding project?
 
 
48. Before Vanguard, when you were with Procentrix, did you also work on Dynamics 365 Customer Engagement?
 
 
49. In which year/time period did you work on Customer Engagement at Procentrix?
 
 
50. At that time, were customer journeys and the other Customer Insights/Marketing features already available within Dynamics 365 Customer Engagement?
 
 
51. Hands-on validation: Can you access our Customer Insights – Journeys environment and demonstrate how you would create the real-time journey for the Lead use case?
 
 
52. If you cannot take remote control because you are outside the organization, can you verbally guide us through exactly where to click and what steps to follow?
 
 
53. From the Customer Insights – Journeys home screen, where would you go first to create this real-time journey?
 
 
54. Since there is no existing “Lead Created” trigger in Recent Triggers, what would you do?
 
 
55. Which type of trigger should be created—“When a record related to a customer is created or updated” or “When a customer interacts with a website/app”? Why?
 
 
56. When creating the New Lead trigger, which Dataverse table should be selected?
 
 
57. Who should be configured as the audience for the New Lead trigger?
 
 
58. Which attribute should contain/identify the audience for that trigger?
 
 
59. Under “When is the trigger activated?”, which change/event should be selected?
 
 
60. Once the New Lead trigger is attached to the journey, what should be added next?
 
 
61. How would you create/select the welcome email and add it to the journey?
 
 
62. After the welcome email, how would you configure the condition to determine whether the Lead opened the email within two days?
 
 
63. What should happen on the “opened” path versus the “not opened within two days” path?
 
 
 
The most heavily tested areas in this R2 were clearly Customer Insights – Journeys hands-on knowledge, trigger/segment concepts, Dataverse, Power Automate, Twilio custom-channel integration, Azure Functions, and your Vanguard onboarding use case. The final portion was particularly important because they moved from conceptual questions into a live Customer Insights – Journeys configuration exercise, where Satyaki shared the environment and asked you to guide the actual clicks and configuration.
 