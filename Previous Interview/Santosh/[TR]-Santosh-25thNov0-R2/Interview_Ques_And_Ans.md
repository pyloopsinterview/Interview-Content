
### PulteGroup – Interview Questions and Summary
 
Candidate: Santosh Raj Onta Client: PulteGroup Interviewer: Scott – IT Manager Vendor: Jcoworkforce Solutions Interview Date: November 25, 2026 Position: Senior Dynamics 365 Finance & Operations Developer Interview Type: Client Screening Interview Employment Type: 100% Remote – Contract-to-Hire
 
### 1\. All questions asked by Scott
 
The following questions are extracted from the interview conversation in chronological order, with minor grammatical corrections for clarity.
 
### Introduction and ERP experience
 
* Have you heard anything about PulteGroup?
 
* Could you please introduce yourself?
 
* Have you ever heard of Lawson ERP?
 
* Does that make sense so far, regarding our current Lawson implementation and transition to Dynamics 365 Finance?
 
* Are you familiar with Positive Pay?
 
* Have you created any Positive Pay integrations?
 
### Dynamics 365 Finance & Operations – Technical and functional experience
 
* What modules are you most familiar with in Dynamics 365?
 
* What kind of things have you built around the Accounts Payable (AP) module?
 
* What integrations and customizations have you developed specifically around Accounts Payable?
 
* What customizations have you built specifically? Can you explain the business and functional requirements behind those customizations?
 
* What kind of development team size are you working with on your most recent projects?
 
* What have you done within the General Ledger (GL) module?
 
* How much have you worked around Trial Balance?
 
* Have you integrated Trial Balance with any other systems?
 
* What systems have you connected to Trial Balance specifically?
 
### Integration and architecture experience
 
* What other downstream systems have you integrated with?
 
* What kind of data was being sent to those downstream systems?
 
* What kind of integration protocols were being used?
 
### Fixed Assets and Cash Flow Forecasting
 
* Have you done anything with the Fixed Assets module?
 
* I see on your resume that you've done some work around Cash Flow Forecasting. Can you explain that specifically?
 
* Have you integrated with any external systems, such as banks, from which you receive your cash flow position?
 
* What data sources do you use to drive your cash flow forecasting models?
 
### Power Platform
 
23\. What have you done using Power Automate?
 
### Closing question
 
24\. What kind of questions do you have for me?
 
### 2\. Information provided by Scott about PulteGroup and the project
 
### Scott's professional background
 
* He is an IT Manager at PulteGroup.
 
* He has been working with PulteGroup for just over 15 years.
 
* He has primarily worked in the finance domain.
 
* He has spent approximately 10 years in IT.
 
* He initially worked as a business user before transitioning into IT and supporting the Lawson ERP application.
 
### Existing ERP system – Lawson
 
PulteGroup currently uses an on-premises Lawson ERP, Version 10, which has been heavily customized over the years to support multiple business operations, including:
 
* Finance
 
* Sales
 
* Construction
 
* Project accounting
 
* Inventory control
 
* Inventory management
 
* House construction costing
 
* Land development costing
 
Over the years, PulteGroup has gradually moved its business-specific functionalities outside Lawson by developing independent custom applications.
 
### PulteGroup's custom applications
 
| Application                     | Business purpose                                   |
| ------------------------------- | -------------------------------------------------- |
| Custom Sales Application        | Managing home sales operations                     |
| Custom Construction Application | Managing construction activities                   |
| House Cost Management           | Tracking all costs associated with building houses |
| Land Cost Management            | Tracking land development costs                    |
| Lawson ERP                      | Core financial accounting and GL processing        |
| Dynamics 365 Finance            | Replacement for the existing Lawson ERP            |
 
The custom applications currently aggregate financial information and send it to Lawson at the General Ledger account level.
 
### 3\. Dynamics 365 Finance implementation
 
PulteGroup is replacing its existing Lawson ERP with Microsoft Dynamics 365 Finance.
 
Scott explained that they intentionally want to keep Dynamics 365 Finance as close to standard functionality as possible. They do not want to heavily customize Dynamics to accommodate their homebuilding-specific business processes because those processes are already managed through their custom applications.
 
| Area                   | Details                                        |
| ---------------------- | ---------------------------------------------- |
| Existing ERP           | Lawson Version 10 – On-premises                |
| New ERP                | Microsoft Dynamics 365 Finance                 |
| Implementation partner | Deloitte                                       |
| Current project phase  | Middle to final stages of application build    |
| Expected go-live       | Sometime in 2027                               |
| Customization strategy | Minimal customization; standard-first approach |
| External integrations  | Approximately 40                               |
| Long-term ownership    | Internal PulteGroup technical team             |
 
### 4\. Integration requirements explained by Scott
 
PulteGroup has approximately 40 integrations with other applications and external systems.
 
Conceptual target architecture based on Scott's explanation, not a confirmed technical integration design.
 
Inbound integrations: Vendor invoices received from multiple external applications, financial transactions, and financial information from custom business applications.
 
Outbound integrations: ACH payments sent to third-party systems, payment-related information, and Positive Pay integrations for fraud prevention.
 
Scott also specifically mentioned that PulteGroup does not use the Accounts Receivable module, because when they sell a house, they receive payment at that time.
 
### 5\. Team size explained by Scott
 
Deloitte implementation developers
 
Plus analysts and business consultants
 
### 5
 
Developers reporting to Scott
 
Internal contractors
 
### 2
 
Dedicated integration developers
 
### 3–4
 
Approximate combined developer count
 
### 10–11 developers
 
There are also several functional consultants, business consultants, and analysts supporting the implementation.
 
### 6\. What Scott is expecting from this position
 
Scott is looking for someone who can join during the implementation phase, understand the existing application, work with Deloitte, and eventually become the technical subject matter expert for Dynamics 365 Finance at PulteGroup.
 
The expected responsibilities include understanding existing customizations and integrations, assisting with the implementation, gaining knowledge from Deloitte, supporting the application after go-live, troubleshooting technical issues, developing future enhancements, and taking long-term technical ownership of the ERP platform.
 
This is not intended to be a short-term development assignment. They want someone who can become a permanent employee and support the organization for many years.
 
### 7\. Interview process and next steps
 
Round 1 – Vendor screening
 
Travyn Schoening – Jcoworkforce Solutions
 
Completed
 
Round 2 – Client screening
 
Scott – IT Manager, PulteGroup
 
Completed – Feedback pending
 
Round 3 – Technical interview
 
PulteGroup Solutions Architect
 
Expected next round, subject to feedback
 
Final hiring decision
 
Contract-to-hire opportunity
 
Scott explained that the next interview would be with the Solutions Architect, who would conduct a more detailed technical discussion around APIs, integrations, and the specific technical requirements of the position.
 
If the technical interview goes well, that would essentially conclude the interview process.
 
Scott said he would communicate with Kenny and the team to determine the next steps. He did not explicitly confirm selection for the next round during this call.
 
### 8\. Important topics to prepare for the next technical round
 
Based on Scott's questions and the project requirements, the following areas should be prioritized.
 
| Technical topic                              | Preparation priority |
| -------------------------------------------- | -------------------- |
| X++ development and practical customizations | Very high            |
| Accounts Payable integrations                | Very high            |
| General Ledger and journal integrations      | Very high            |
| Trial Balance export and integrations        | Very high            |
| REST APIs, OData and custom services         | Very high            |
| ACH payment integrations                     | Very high            |
| Positive Pay integrations                    | Very high            |
| Data Management Framework (DMF)              | High                 |
| Azure Functions and Service Bus              | High                 |
| Kubernetes, Docker and AKS                   | High                 |
| Electronic Reporting (ER)                    | High                 |
| Fixed Assets                                 | High                 |
| Cash Flow Forecasting                        | High                 |
| Bank integrations and reconciliation         | High                 |
| Power Automate and business events           | High                 |
| Batch processing and SysOperation Framework  | High                 |
| Chain of Command and event handlers          | High                 |
| Financial dimensions                         | High                 |
| Production support and troubleshooting       | High                 |
| Azure DevOps and CI/CD                       | High                 |
 
### 9\. Overall interview assessment
 
Positive aspects: The conversation was professional and informative. Scott provided considerable detail about the existing ERP, modernization strategy, integrations, team structure, and long-term expectations. You demonstrated familiarity with Dynamics 365 development, enterprise integrations, Azure technologies, Power Automate, technical leadership, and application ownership. You also expressed interest in a long-term opportunity, which aligns with PulteGroup's hiring expectations.
 
Areas of concern: Scott repeatedly asked for specific hands-on examples involving Accounts Payable, General Ledger, Trial Balance, Fixed Assets, Positive Pay, bank integrations, and Cash Flow Forecasting. Several answers demonstrated conceptual knowledge rather than direct implementation experience. This could be a concern because the position is heavily focused on core financial modules rather than Dynamics 365 CE. Before the next round, prepare concrete examples from your actual experience, including business requirements, technical designs, APIs, X++ classes, integration protocols, and troubleshooting scenarios. Avoid claiming implementation experience that you cannot explain in technical depth.
 
### 10\. Conclusion and complete interview summary
 
The interview wi
 