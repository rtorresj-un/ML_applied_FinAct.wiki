## Business understanding
Statement of Business Objective:
The main goal of the project is to create a forecasting model on provisions for insurance companies. First, let's see some concepts related:

The insurance business is to offer benefits for covering several types of risks. This benefits are paid to the insured (or customer) in form of periodic payments (or premiums) when the determined claim takes place. 

- Claims dynamics: Premiums refer to the regular payments that an insured person makes to the insurance company to keep their coverage active. The development of a claim requires time. The presence of this delay in the processing of a claim forces the insurer to have capital to settle these claims in the future.

- The inverted production cycle of the insurance market and the claim dynamics motivate the need for reserving and the design of predictive modeling tools to estimate reserves. In insurance, the premium income precedes the costs. An insurer will charge a client a premium, before actually knowing how costly the insurance policy or contract will become. In typical manufacturing industry this is not the case and the manufacturer knows - before selling a product - what the cost of producing this product was. At a specified evaluation moment the insurer will predict outstanding liabilities with respect to contracts sold in the past. This is the claims reserve or loss reserve; it is the capital necessary to settle open claims from past exposures. It is a very important element on the balance sheet of the insurer, more specifically on the liabilities side of the balance sheet, as could be a large source of costs that could be determinant for a company's financial results.

Statement of Data Mining Objective

- The objective of data mining procedure is to establish a solid base from where the diagnosis, modeling techniques and conclusions could be accurately and useful for the business. Particularly, the building of provisions data base includes identificaiton of claims, reserves and costs associated to insurances issued from 1987 to 1997, which are covering 10 year span of development of benefits.

- The data mining procedure will be used as source of information for the development of Machine Learning forecasting techniques which are intended to improve an industry standard, most known as the *chain ladder method*.

Statement of Success Criteria

As the business needs are related directly with the liabilities optimization, diminishing costs and making a more efficient use of capital resources, next are presented tow main indicators of the project's contributions: 

- In line with the data mining objective, the success criteria must be determined by the improvement of backtesting metrics compared to the base model mentioned before. 

- As well as the data analysis and business understanding is useful for modelling purposes, any relevant conclusion in this way must be included in results and could be a success measurement of the project.

...

Focuses on understanding the project objectives and requirements from a business perspective, then converting this knowledge into a data mining problem definition and a preliminary plan designed to achieve the objectives.

##  Data understanding

Initial Data Analysis (IDA)

Aim of IDA: execute accurate analysis of available database.

Metadata setup: is the document that describes the inventory and structure of data, on most ocassions the variables are unstructured;
Data cleaning: filtering errors and dealing with information quality issues;
Data screening: reviewing step on data cleaning procedures that allows to detect and correct data quality issues;
Lastly, is preferred to conduct initial data reporting.

``

## Data preparation

In order to correct the issues observed on data exploration we need to clean our loss database. 

References: 
- Meyers, G. (2015). Stochastic loss reserving using Bayesian MCMC models. Arlington: Casualty Actuarial Society. Retrieved from: https://www.casact.org/publications-research/research/research-resources/loss-reserving-data-pulled-naic-schedule-p