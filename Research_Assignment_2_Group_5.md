# Balancing Cost and Performance in Serverless Computing: A Case Study of SPAR NL

**CST8912 - 011 - Group 5**

- **Prepared By:** Ellie Zheng #041078727, David Han #041290819, Hussein Dawod #040971906
- **Professor:** Ragini Madaan
- **Program of Study:** Cloud Development and Operations
- **Course of Study:** Cloud Solutions Architecture
- **Date of Submission:** 2026-12-02

## Table of Contents

- [1. Introduction](#1-introduction)
  - [1.1 Why We Selected SPAR NL](#11-why-we-selected-spar-nl)
  - [1.2 Research Scope](#12-research-scope)
    - [1.2.1 Theory (Literature and Case Analysis)](#121-theory-literature-and-case-analysis)
    - [1.2.2 Proposed Demo Project (Future Work)](#122-proposed-demo-project-future-work)
- [2. Research Questions / Problem Statement](#2-research-questions--problem-statement)
  - [2.1 Problem Statement](#21-problem-statement)
  - [2.2 Main Research Question](#22-main-research-question)
  - [2.3 Supporting Questions](#23-supporting-questions)
- [3. Methodology](#3-methodology)
- [4. Literature Review](#4-literature-review)
  - [4.1 The Economics of Serverless Computing](#41-the-economics-of-serverless-computing)
  - [4.2 Performance and the Cold-start Problem](#42-performance-and-the-cold-start-problem)
  - [4.3 Azure Hosting Options: Balancing Cost and Performance](#43-azure-hosting-options-balancing-cost-and-performance)
  - [4.4 Serverless Integration in Retail: The SPAR NL Case](#44-serverless-integration-in-retail-the-spar-nl-case)
  - [4.5 Research Gap](#45-research-gap)
- [5. Findings / Results](#5-findings--results)
  - [5.1 Cost Distribution](#51-cost-distribution)
    - [5.1.1 Hosting Plans](#511-hosting-plans)
    - [5.1.2 Billing Models of the Two Plans](#512-billing-models-of-the-two-plans)
    - [5.1.3 Estimated Monthly Cost at SPAR NL’s Reported Volume](#513-estimated-monthly-cost-at-spar-nls-reported-volume)
  - [5.2 Workload Differences and Hosting Choices, and Trade-offs Between Usage-Based Costs and Response Time (Hussein Dawod)](#52-workload-differences-and-hosting-choices-and-trade-offs-between-usage-based-costs-and-response-time-hussein-dawod)
    - [5.2.1 Workload Differences and Hosting Choices](#521-workload-differences-and-hosting-choices)
    - [5.2.2 Trade-offs Between Usage-Based Costs and Response Time](#522-trade-offs-between-usage-based-costs-and-response-time)
  - [5.3 Scalability and Monitoring](#53-scalability-and-monitoring)
    - [5.3.1 Workload Patterns](#531-workload-patterns)
    - [5.3.2 Processing Stages and Scaling](#532-processing-stages-and-scaling)
    - [5.3.3 Operational Visibility](#533-operational-visibility)
    - [5.3.4 Monitoring Capabilities and Gaps](#534-monitoring-capabilities-and-gaps)
- [6. Analysis & Discussion](#6-analysis--discussion)
  - [6.1 Cost and Performance Trade-offs](#61-cost-and-performance-trade-offs)
  - [6.2 Event-Driven Architecture](#62-event-driven-architecture)
  - [6.3 Scalability and Monitoring](#63-scalability-and-monitoring)
- [7. Conclusion](#7-conclusion)
- [8. References](#8-references)
- [9. Group Work Division Table](#9-group-work-division-table)

**List of Figures and Tables**

- Figure 1: End-to-End Latency
- Figure 2: Cost Structure
- Table 1: Work Breakdown Table

## 1. Introduction

Serverless computing lets an organization run code and workflows without provisioning or managing servers. The cloud provider handles scaling, availability, and patching, and the organization pays only for what it uses. Retailers connect many systems: point-of-sale, ERP, warehousing, finance, and suppliers. For them, serverless integration offers event-driven data flows that scale with order peaks, less infrastructure to maintain, and a modular design in which one component can be replaced without rebuilding the whole framework.

### 1.1 Why We Selected SPAR NL

We chose SPAR NL because it is a well-documented, real-world example of a retailer moving from legacy middleware to serverless computing. SPAR NL runs nearly 450 convenience stores in the Netherlands, operated by independent owners under a co-operative model. Its legacy setup had clear problems. Legacy omnichannel retail systems and custom point-of-sale add-ons made it hard to adopt new industry solutions, such as food service or online delivery, and headquarters could not easily track orders, products, or errors across retail, finance, and warehousing systems. With Microsoft and HSO, SPAR NL built an event-driven, serverless Azure integration platform that connects existing on-premises services and scalable cloud apps, using Azure Functions, Logic Apps, Event Grid, and Azure Storage. The case also gives measurable outcomes: roughly 6,000 to 10,000 order messages per day, nearly 50 connected producers and consumers, and teams spotting potential failures before shop owners do and usually correcting them the same day. That makes it well suited to an evidence-based analysis.

### 1.2 Research Scope

The question we are digging into is: How can an event-driven, serverless retail integration platform like SPAR NL’s be configured to balance operating cost against performance, and at what workload levels does it make sense to move from the Azure Functions Consumption plan to a Premium plan?

The research scope can be split into two parts:

#### 1.2.1 Theory (Literature and Case Analysis)

- The economics of serverless computing

- Performance and the cold-start problem

- Azure hosting options: balancing cost and performance

- Serverless integration in retail: the SPAR NL case

- Research gap

#### 1.2.2 Proposed Demo Project (Future Work)

Build a scaled-down version of the batch-file pipeline in the diagram: SFTP/Blob upload -\> Logic App (on-ramp) -\>Blob container -\> Event Grid -\> Azure Functions (validate-\> translate -\> process) -\> Logic App (off-ramp) -\> destination container.

- Study the performance: end-to-end latency, cold-start duration, throughput, error and retry rate. Collect data.

- Study the cost: project a monthly cost under different scenarios.

- Recommendation: Propose recommendations based on performance and cost.

## 2. Research Questions / Problem Statement

### 2.1 Problem Statement

Retail integration systems must process data efficiently across fluctuating workloads, from routine batch processing to high-volume order spikes. Maintaining pre-warmed compute capacity minimizes cold-start latency but increases base operating costs. Conversely, simply scaling compute resources does not resolve downstream processing bottlenecks. This study examines how SPAR NL managed these trade-offs and outlines the key empirical metrics retailers require when selecting hosting models for similar workflows.

### 2.2 Main Research Question

How did SPAR NL balance cost efficiency, performance, and operational needs when adopting serverless computing for retail integration?

### 2.3 Supporting Questions

- What business drivers prompted SPAR NL to migrate from its legacy integration platform, and how do key Azure components support its core workflows?

- Why were different hosting plans assigned to specific workloads, and which workload characteristics govern the trade-off between cost and latency?

- How does the system architecture handle auto-scaling and fault diagnosis, and what metrics are needed to evaluate the cost-effectiveness of provisioned capacity?

## 3. Methodology

This study adopts a qualitative, single-case study design based on documentary and architectural analysis. The sources include Microsoft’s official SPAR NL case study and technical documentation for Azure Integration Services (Microsoft, 2023, 2026a, 2026b, 2026c), as well as the peer-reviewed research on serverless architecture discussed in Section 4.

The evaluation compares the Azure Functions Consumption and Premium hosting plans across SPAR NL’s order processing and product-data synchronization workflows, focusing on four architectural dimensions: cost structure, execution latency, scalability, and system observability. Because the case does not include billing figures, we compare the plans by looking at usage-based charges and the cost of keeping Premium capacity available. This study uses secondary case data and a preliminary demo run on the Consumption plan. A full comparison of the two hosting plans is planned for future work.

## 4. Literature Review

### 4.1 The Economics of Serverless Computing

Early research presented serverless computing mainly as a way to cut costs. Studying two early adopters of AWS Lambda, Adzic and Chatley (2017) found that moving an application to the Lambda deployment architecture reduced hosting costs by between 66% and 95%. They argue that the billing model also changes how systems are designed. Because billing is proportional to usage rather than reserved capacity, there is no longer an economic reason to bundle different tasks into one service to share capacity. This supports building small, single-purpose functions, which is the approach SPAR NL took. More recent work is more cautious. Practitioner studies suggest that applications with high throughput may not be cost-effective in serverless computing. This suggests that the cost advantage depends on the workload rather than being guaranteed.

### 4.2 Performance and the Cold-start Problem

The main performance weakness of serverless platforms is the cold-start problem. Shahrad et al. (2020) explained that a function starts quickly when its code is ready in memory (a warm start) but must be loaded from persistent storage otherwise (a cold start). Their analysis of the entire Azure Functions production workload found that most functions are invoked very infrequently, but invocation frequencies span an 8-order-of -magnitude range. They also found that 50% of functions have an average execution time under one second, so a cold start lasting several seconds can dominate total response time. Manner et al. (2018) benchmarked cold starts on AWS Lambda and Azure Functions. They showed that programming language, package size, and memory/CPU settings significantly affect cold-start latency. Together, these studies show that serverless performance cannot be separated from configuration choices.

### 4.3 Azure Hosting Options: Balancing Cost and Performance

Cloud providers have responded by offering plans that reduce cold starts at an extra cost. Microsoft’s documentation states that the Azure Functions Premium plan helps avoid cold starts with warm instances, but also that every Premium plan has at least one active (billed) instance at all times. The Premium plan therefore gives up part of the “pay only for what you use” model in exchange for predictable latency. When the plan was launched, Microsoft also released a sample Durable Function that moves a function between the Consumption and Premium plans on a schedule to optimize cost. This shows that the provider itself treats plan selection as a cost–performance trade-off that changes with the workload.

### 4.4 Serverless Integration in Retail: The SPAR NL Case

The SPAR NL case shows this trade-off in a real retail setting. Working with Microsoft and HSO, SPAR NL built an event-driven, serverless Azure integration platform that connects existing on-premises services and scalable cloud apps. SPAR NL did not pick one plan for everything. It used the Consumption plan for most workloads and the Premium plan for large workloads such as product orders, where extra compute was needed to keep latency low. The platform handles roughly 6,000 to 10,000 order messages per day. The case, however, is a vendor-published success story. It explains what SPAR NL chose but gives no measured data on why that split was cost-effective.

### 4.5 Research Gap

The literature establishes that serverless can greatly reduce costs (Adzic & Chatley, 2017), and that cold starts are a serious performance concern that depends on workload and configuration (Shahrad et al., 2020; Manner et al., 2018). Providers offer pre-warmed plans to address this at a fixed cost. However, few studies measure at what workload level a retail integration pipeline should move from the Consumption plan to the Premium plan. The SPAR NL case shows this decision being made in practice, but without published evidence. Further testing could track could run the same retail workflow under both plans at different traffic levels to estimate the cost and latency trade-off.

## 5. Findings / Results

### 5.1 Cost Distribution

#### 5.1.1 Hosting Plans

According to the published case, SPAR NL runs most of their workloads on the cost-efficient Consumption plan but some selected workloads on the Premium plan to secure smooth operation without suffering from the cold-start delays (Microsoft, 2023). The published case did not specify how many functions run on each plan, the instance sizes being used, or the platform’s actual monthly cost.

#### 5.1.2 Billing Models of the Two Plans

The two plans charge for different things. The Consumption plan bills per execution and per unit of resource consumption, measured in gigabyte-seconds (GB-s), and includes a monthly free grant of 1 million executions and 400,000 GB-s per subscription (Microsoft, 2026c). The Premium plan bills for allocated instances (vCPU and memory) for as long as they are provisioned. Every Premium plan keeps at least one active, billed instance at all times (Microsoft, 2026c). As a result, a Premium plan has a fixed monthly cost even when no messages are processed.

#### 5.1.3 Estimated Monthly Cost at SPAR NL’s Reported Volume

Because Microsoft’s case study publishes no cost data, we estimated monthly compute costs from SPAR NL's reported volume of 6,000 to 10,000 order messages per day (Microsoft, 2023). We used the following assumptions:

- a 30-day month

- three function executions per message (validate, translate, process)

- two types of workloads: Workload A: “most workloads”, Workload B: product orders

|                     | Workload A: “most workload”                                                       | Workload B: product orders                                      |
|---------------------|-----------------------------------------------------------------------------------|-----------------------------------------------------------------|
| Pattern             | Low volume, occasional batches (for example, a few hundred product sales records) | High volume and bursty (for example, a flood of product orders) |
| Latency Requirement | Tolerant: a few seconds of delay is fine                                          | Sensitive: must stay fast                                       |
| SPAR NL’s plan      | Consumption                                                                       | Premium                                                         |

- Run each workload on both plans

|            | Consumption Plan                        | Premium Plan                                     |
|------------|-----------------------------------------|--------------------------------------------------|
| Workload A | SPAR’s choice                           | Shows the cost of Premium when it is not needed. |
| Workload B | Shows the latency penalty (cold starts) | SPAR’s choice                                    |

- What to measure in each run


- Cold-start count and duration

- P50 and p95 end-to-end latency

- Throughput during the burst

- Cost of each run, and projected monthly cost

- Errors and retries

- Execution duration and memory

We have built a demo project based on Azure’s serverless solution, such as Azure Functions, Azure Logic Apps, Azure Blob Storage containers, Azure Storage accounts, Blob containers, Azure Event Grid, etc.

A sample output data is like below:

Test case: Workload A in Consumption Plan - 1,000 files uploaded in 6 minutes, Random distribution timewise.

![](media/image1.png)

*Figure 1: End-to-End Latency*

Cost structure:

![](media/image2.png)

*Figure 2: Cost Structure*

(more data will be provided in the final version)

### 5.2 Workload Differences and Hosting Choices, and Trade-offs Between Usage-Based Costs and Response Time (Hussein Dawod)

#### 5.2.1 Workload Differences and Hosting Choices

SPAR NL uses an event-driven architecture, which means that actions are triggered by specific events, messages are sent and received on a per minute, daily and weekly basis. SPAR NL uses Azure functions to execute one function per task; this ensured a need-based workflow that only did operations as necessary. As well, they use five common sense domains which organize interfaces, they are order interfaces that deal with important orders, the price and articles interfaces that deal with Azure Storage and Point-of-Sale systems, the assortment interfaces that deals with different kinds of products stored, and the generic interfaces which deal with invoices. In addition to the event driven architecture, SPAR NL also uses the pipes and filters architectural pattern. (Customer Stories)

#### 5.2.2 Trade-offs Between Usage-Based Costs and Response Time

SPAR NL uses two plans to deal with their use of Azure, Consumption and Premium plans. The consumption plan is a plan that uses resources as needed based on event triggers billing only when necessary, whereas the premium plan is meant for constant high-performance workloads in which the billing is continuous based on the resources used dynamically. As well, they use Azure File Sync and Event Grid to have fast access to files and to handle event routing. SPAR NL has orders that are sent on a schedule or on demand, or they may process massive order volumes ranging from approximately between 6000 and 10000 orders daily. It is evident that the consumption plan would be used for the scheduled on-demand orders and that the premium plan would be used for the massive order volumes. The trade-offs here are that if those scheduled/on-demand orders unexpectedly increase in volume, then it would be difficult to handle that workload despite the low cost, on the other hand if daily orders were to be less in volume not consuming many resources, then the costs of running premium plan would become unnecessary for that situation. Though, one significant benefit of the premium plan is the avoidance of cold starts. (Customer Stories)

### 5.3 Scalability and Monitoring

#### 5.3.1 Workload Patterns

The case study outlines two primary traffic profiles: 6,000 to 10,000 order messages sent throughout the day, and periodic product-data batches containing several hundred items (Microsoft, 2023).

#### 5.3.2 Processing Stages and Scaling

For product-data synchronization, incoming batch files trigger event-driven integration workflows via storage events, decoupling file ingestion from downstream processing (Microsoft, 2023). Although Azure Functions supports dynamic auto-scaling based on trigger types and hosting plans (Microsoft, 2026c), the published case does not confirm whether SPAR NL configured independent scaling rules for each stage of the pipeline.

#### 5.3.3 Operational Visibility

Operational improvements are attributed to standardized resource naming and tagging, domain-based interface grouping, and routing event notifications directly to the individuals responsible for the affected workflow (Microsoft, 2023). SPAR NL notes that this structure enabled the team to detect potential issues proactively and usually resolve them the same day (Microsoft, 2023).

#### 5.3.4 Monitoring Capabilities and Gaps

Azure Functions integrates with Azure Monitor for log aggregation, execution metrics, and error diagnostics (Microsoft, 2026b). A future prototype could track cold-start frequency and duration, p95 end-to-end latency, and the number of active instances during busy periods. The published case provides neither these measurements nor a cost breakdown by plan (Microsoft, 2023). Together, these figures would help a retailer assess whether the reduction in delivery time justifies the cost of additional capacity.

## 6. Analysis & Discussion

### 6.1 Cost and Performance Trade-offs

SPAR NL’s reported order volume provides a starting point for estimating costs. Assuming three function executions per message and a 30-day month, 6,000 to 10,000 order messages per day would generate about 540,000 to 900,000 executions per month. To estimate the Consumption cost, we would also need to know how long each function runs and how much memory it uses. The preliminary test in Section 5.1.3 shows how the Consumption plan performed for one workload. Running the same workload on Premium would help determine whether faster processing during a burst justifies the cost of keeping an instance warm.

### 6.2 Event-Driven Architecture

In the context of event-driven architecture, there is decoupling between producers and consumers, which allows for flexibility. Since there is decoupling, data consistency is not always as reliable when events occur. There can be a delay in the reflection of the change on the consumer end from the producer. This separation of data consistency is tolerable for certain workflows, as opposed to others. Since this architecture operates in an asynchronous manner, error handling is not directly achievable and is instead handled with a separate process. Data loss is another problem that can be handled by persisting events that are in the process of delivery. (Microsoft, 2026a)

### 6.3 Scalability and Monitoring

Daily order totals alone do not show how quickly messages arrive during peak periods. To understand whether additional capacity would help, a retailer needs to track how long each order takes to reach its destination and where delays occur along the way. For example, if the warehouse system is slow to accept messages, adding more Azure Functions instances may increase costs without getting orders to the warehouse any sooner. Moving integration workloads to Azure can also shift spending from upfront server purchases (CapEx) to ongoing cloud charges (OpEx). For the finance team, this means budgeting for both usage-based charges and the cost of keeping Premium capacity available during quieter periods.

## 7. Conclusion

SPAR NL balanced cost and performance by choosing an Azure Functions hosting plan for each workload. It used the Consumption plan for most workloads to keep costs tied to usage, and the Premium plan for large workloads such as product orders, where delays could affect delivery to finance and warehouse systems. The move from legacy middleware to an event-driven platform also made problems easier to trace. SPAR’s team reported that it could identify issues before shop owners noticed them and usually resolve them the same day (Microsoft, 2023). The published case does not establish when Premium becomes cost-effective. Further testing could compare cost per message and end-to-end processing time across both plans under typical and peak loads to estimate when Premium’s additional cost is justified.

## 8. References

Adzic, G., & Chatley, R. (2017). Serverless computing: Economic and architectural impact. In *Proceedings of the 2017 11th Joint Meeting on Foundations of Software Engineering (ESEC/FSE ‘17)* (pp. 884–889). ACM. https://doi.org/10.1145/3106237.3117767

Manner, J., Endreß, M., Heckel, T., & Wirtz, G. (2018). Cold start influencing factors in function as a service. In *2018 IEEE/ACM International Conference on Utility and Cloud Computing Companion (UCC Companion)*. IEEE.

Microsoft. (2023, February 22). *SPAR NL readies for the future of retail with Azure Integration Services*. Microsoft Customer Stories. https://www.microsoft.com/en/customers/story/1607488243744944969-spar-nl-readies-future-retail-with-azure-integration-services

Microsoft. (2026a, March 7). *Event-driven architecture style*. Microsoft Learn. https://learn.microsoft.com/en-us/azure/architecture/guide/architecture-styles/event-driven

Microsoft. (2026b, September 15). *Monitor executions in Azure Functions*. Microsoft Learn. https://learn.microsoft.com/en-us/azure/azure-functions/functions-monitoring

Microsoft. (2026c, November 17). *Azure Functions hosting options*. Microsoft Learn. https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale

Shahrad, M., Fonseca, R., Goiri, Í., Chaudhry, G., Batum, P., Cooke, J., Laureano, E., Tresness, C., Russinovich, M., & Bianchini, R. (2020). Serverless in the wild: Characterizing and optimizing the serverless workload at a large cloud provider. In *2020 USENIX Annual Technical Conference (USENIX ATC 20)* (pp. 205–218). USENIX Association.

## 9. Group Work Division Table

| Task/Section | Assigned To | Deadline | Specific Tasks |
|---|---|---|---|
| Introduction | David | 2026-12-1 | Introduce serverless computing in retail integration, explain why the group selected SPAR NL, and state the agreed research question and scope. |
| Literature Review | David | 2026-12-1 | Review relevant sources on serverless computing, event-driven integration, and cost and performance trade-offs. Explain how these sources inform the SPAR NL case study and include citations. |
| Research Questions and Methodology | Ellie | 2026-12-1 | Define the research problem and questions. Describe the case study approach, the sources used, and how the group examined cost, performance, and operational needs. |
| Findings & Analysis | 5.1 & 6.1 Business Problem and Azure Architecture - David<br>5.2 & 6.2 Hosting Choices and Cost–Latency Trade-offs - Hussein<br>5.3 & 6.3 Scalability and Monitoring - Ellie | 2026-12-2 | Claim each person’s task and complete it before the deadline. |
| Conclusion | Ellie | 2026-12-2 | Use the group’s findings to answer the research question and explain what the published evidence leaves uncertain about actual costs and response times. |
| Editing & Proofreading | Ellie and David | 2026-12-2 | Ellie: Combine the sections, smooth transitions, standardize formatting, and update the table of contents. David: Review technical claims, diagrams, and citations. Each member proofreads their own section before handing it in. |

*Table 1: Work Breakdown Table*


