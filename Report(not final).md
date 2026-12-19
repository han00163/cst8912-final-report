# Balancing Cost and Performance in Serverless Computing: A Case Study of SPAR NL

**CST8912 - 011 - Group 5 — Final Report**

- **Prepared By:** Ellie Zheng #041078727, David Han #041290819, Hussein Dawod #040971906
- **Professor:** Ragini Madaan
- **Program of Study:** Cloud Development and Operations
- **Course of Study:** Cloud Solutions Architecture
- **Date of Submission:** [to be updated]

## Table of Contents

- [1. Introduction](#1-introduction)
  - [1.1 Why We Selected SPAR NL](#11-why-we-selected-spar-nl)
  - [1.2 Research Scope](#12-research-scope)
    - [1.2.1 Theory (Literature and Case Analysis)](#121-theory-literature-and-case-analysis)
    - [1.2.2 Demo Project](#122-demo-project)
- [2. Research Questions / Problem Statement](#2-research-questions--problem-statement)
  - [2.1 Problem Statement](#21-problem-statement)
  - [2.2 Main Research Question](#22-main-research-question)
  - [2.3 Supporting Questions](#23-supporting-questions)
- [3. Methodology](#3-methodology)
  - [3.1 Research Design](#31-research-design)
  - [3.2 Test Environment](#32-test-environment)
  - [3.3 Configurations Compared](#33-configurations-compared)
  - [3.4 Workload Patterns](#34-workload-patterns)
  - [3.5 Measurements](#35-measurements)
  - [3.6 Cost Projection](#36-cost-projection)
- [4. Literature Review](#4-literature-review)
  - [4.1 The Economics of Serverless Computing](#41-the-economics-of-serverless-computing)
  - [4.2 Performance and the Cold-start Problem](#42-performance-and-the-cold-start-problem)
  - [4.3 Azure Hosting Options: Balancing Cost and Performance](#43-azure-hosting-options-balancing-cost-and-performance)
  - [4.4 Serverless Integration in Retail: The SPAR NL Case](#44-serverless-integration-in-retail-the-spar-nl-case)
  - [4.5 Research Gap](#45-research-gap)
- [5. Findings / Results](#5-findings--results)
  - [5.1 Findings from the SPAR NL Case](#51-findings-from-the-spar-nl-case)
    - [5.1.1 Hosting Plans](#511-hosting-plans)
    - [5.1.2 Billing Models](#512-billing-models)
    - [5.1.3 Workload Differences and Hosting Choices](#513-workload-differences-and-hosting-choices)
    - [5.1.4 Scalability and Monitoring in the Case](#514-scalability-and-monitoring-in-the-case)
  - [5.2 Experimental Results](#52-experimental-results)
    - [5.2.1 Latency by Arrival Pattern](#521-latency-by-arrival-pattern)
    - [5.2.2 Cold Start and Idle Time](#522-cold-start-and-idle-time)
    - [5.2.3 Effect of One Always-Ready Instance](#523-effect-of-one-always-ready-instance)
    - [5.2.4 Reliability](#524-reliability)
    - [5.2.5 Execution Amplification](#525-execution-amplification)
    - [5.2.6 Measured Cost](#526-measured-cost)
    - [5.2.7 Projected Monthly Cost at SPAR NL’s Volume](#527-projected-monthly-cost-at-spar-nls-volume)
  - [5.3 Summary of Findings](#53-summary-of-findings)
- [6. Analysis & Discussion](#6-analysis--discussion)
  - [6.1 Cost and Performance Trade-offs](#61-cost-and-performance-trade-offs)
  - [6.2 Event-Driven Architecture](#62-event-driven-architecture)
  - [6.3 Scalability and Monitoring](#63-scalability-and-monitoring)
  - [6.4 When Does Warm Capacity Make Sense?](#64-when-does-warm-capacity-make-sense)
- [7. Recommendations](#7-recommendations)
- [8. Limitations and Future Work](#8-limitations-and-future-work)
- [9. Conclusion](#9-conclusion)
- [10. References](#10-references)
- [11. Group Work Division Table](#11-group-work-division-table)
- [Appendix A: Run Log](#appendix-a-run-log)

**List of Figures and Tables**

- Figure 1: Demo Pipeline Architecture
- Table 1: Test Environment
- Table 2: Configurations Compared
- Table 3: Workload Patterns
- Table 4: End-to-End Latency by Arrival Pattern and Configuration
- Figure 2: End-to-End Latency over Time, Random Arrivals (flexR1, On Demand)
- Table 5: Cold-Start Latency by Idle Time
- Table 6: Executions per Order, December 17 (8,635 Orders)
- Table 7: Evidence for Execution Amplification
- Figure 3: Execution Amplification: One Output Write, Several Events, Several Runs
- Table 8: Billed Cost by Meter, December 2026 to Date (Cost Management Export)
- Figure 4: Billed Cost of the November On-Demand Test Session
- Table 9: Projected Monthly Cost at SPAR NL’s Reported Volume (Current Pipeline Design)
- Table 10: Summary of Findings
- Table 11: Work Breakdown Table
- Table A1: Run Log

## 1. Introduction

Serverless computing lets an organization run code and workflows without provisioning or managing servers. The cloud provider handles scaling, availability, and patching, and the organization pays only for what it uses. Retailers connect many systems: point-of-sale, ERP, warehousing, finance, and suppliers. For them, serverless integration offers event-driven data flows that scale with order peaks, less infrastructure to maintain, and a modular design in which one component can be replaced without rebuilding the whole framework.

### 1.1 Why We Selected SPAR NL

We chose SPAR NL because it is a well-documented, real-world example of a retailer moving from legacy middleware to serverless computing. SPAR NL runs nearly 450 convenience stores in the Netherlands, operated by independent owners under a co-operative model. Its legacy setup had clear problems. Legacy omnichannel retail systems and custom point-of-sale add-ons made it hard to adopt new industry solutions, such as food service or online delivery, and headquarters could not easily track orders, products, or errors across retail, finance, and warehousing systems. With Microsoft and HSO, SPAR NL built an event-driven, serverless Azure integration platform that connects existing on-premises services and scalable cloud apps, using Azure Functions, Logic Apps, Event Grid, and Azure Storage. The case also gives measurable outcomes: roughly 6,000 to 10,000 order messages per day, nearly 50 connected producers and consumers, and teams spotting potential failures before shop owners do and usually correcting them the same day. That makes it well suited to an evidence-based analysis.

### 1.2 Research Scope

The question we are digging into is: How can an event-driven, serverless retail integration platform like SPAR NL’s be configured to balance operating cost against performance, and under what workload conditions (volume, arrival pattern and idle periods) does paying for always-warm capacity become worthwhile compared with pay-per-use hosting on the Azure Functions Flex Consumption plan?

We define “worthwhile” as a measurable latency improvement (for example, a lower p95 end-to-end latency) that justifies the additional monthly cost.

The research scope can be split into two parts:

#### 1.2.1 Theory (Literature and Case Analysis)

- The economics of serverless computing

- Performance and the cold-start problem

- Azure hosting options: balancing cost and performance

- Serverless integration in retail: the SPAR NL case

- Research gap

#### 1.2.2 Demo Project

We built a scaled-down version of SPAR NL’s batch-file pipeline. Synthetic XML orders are uploaded to an `inbound` Blob container. Azure Event Grid then notifies three Azure Functions in sequence (validate → translate → process). Each function reads from one container and writes to the next (`to-translate`, `to-process`, `to-deliver`). The SFTP and Logic App on-ramp and off-ramp stages from the case were omitted to isolate the Functions hosting decision (see Figure 1). The code is available at https://github.com/han00163/CST8912_research.

- Study the performance: end-to-end latency, cold-start duration, throughput, error and retry rate.
- Study the cost: measure the billed cost of the tests and project a monthly cost at SPAR NL’s reported volume.
- Recommendation: propose recommendations based on performance and cost.

## 2. Research Questions / Problem Statement

### 2.1 Problem Statement

Retail integration systems must process data efficiently across fluctuating workloads, from routine batch processing to high-volume order spikes. Maintaining pre-warmed compute capacity minimizes cold-start latency but increases base operating costs. Conversely, simply scaling compute resources does not resolve downstream processing bottlenecks. This study examines how SPAR NL managed these trade-offs and outlines the key empirical metrics retailers require when selecting hosting models for similar workflows.

### 2.2 Main Research Question

How can an event-driven, serverless retail integration platform like SPAR NL’s be configured to balance operating cost against performance, and under what workload conditions (volume, arrival pattern and idle periods) does paying for always-warm capacity become worthwhile compared with pay-per-use hosting on the Azure Functions Flex Consumption plan?

### 2.3 Supporting Questions

- How do end-to-end latency and reliability differ between pay-per-use hosting (Flex Consumption, on demand) and paid warm capacity (one always-ready instance) under different arrival patterns and idle periods?
- What drives the operating cost of an event-driven serverless pipeline, and how does it scale to SPAR NL’s reported volume of 6,000 to 10,000 orders per day?
- Which configuration choices, beyond the hosting plan, most affect cost and performance, and which metrics are needed to evaluate them?

## 3. Methodology

### 3.1 Research Design

This study combines a documentary case analysis with a controlled experiment. The case analysis uses Microsoft’s official SPAR NL case study, technical documentation for Azure Integration Services (Microsoft, 2023, 2026a, 2026b, 2026c), and the peer-reviewed research on serverless architecture discussed in Section 4. The experiment measures the performance and cost of a scaled-down prototype of SPAR NL’s batch-file pipeline under different hosting configurations and workload patterns.

### 3.2 Test Environment

Figure 1 shows the architecture of the demo pipeline and the monitoring used to collect the results. Table 1 lists its configuration.

![](media/architecture.png)

*Figure 1: Demo Pipeline Architecture*

| Item | Value |
|---|---|
| Region | Mexico Central |
| Subscription | Azure for Students |
| Function App | `spar-flex-han00163`, Flex Consumption, Linux, Python 3.12, instance memory 2,048 MB, maximum 100 on-demand instances |
| Storage | `spardemo1`, StorageV2, Hot tier, LRS, hierarchical namespace enabled, four containers |
| Eventing | Event Grid system topic `spar-storage-topic`, three subscriptions (one per container, BlobCreated events only) |
| Monitoring | Application Insights `sparflexhan00163` (requests not sampled) |
| Code | The same commit (`4616283`) was used for all runs |
| Test data | Synthetic XML orders with 3–10 lines each (about 700 bytes), from 450 fictitious stores, generated from the run ID |

*Table 1: Test Environment*

### 3.3 Configurations Compared

| Scenario | Configuration | When tested |
|---|---|---|
| S1: Pay-per-use | Flex Consumption, on demand, no always-ready instances | Nov 19 (9 runs); Dec 17 (`check1`); Dec 18 (3 runs) |
| S2: Paid warm capacity | Flex Consumption with one always-ready instance (blob trigger group) | Dec 17, 8:26–10:03 pm (15 runs) |
| S3: Premium EP1 | Not deployable: the subscription has an EP1 quota of 0 in Mexico Central, and the quota increase request was refused | Cost taken from the portal’s estimate (US$160.52 per month) |

*Table 2: Configurations Compared*

Because Premium EP1 could not be deployed, Flex Consumption with one always-ready instance was used to approximate the always-warm behaviour of the Premium plan. The two are not identical: Premium uses larger instances (1 vCPU, 3.5 GB) and keeps pre-warmed instances available during scale-out (Microsoft, n.d.-c).

### 3.4 Workload Patterns

| Pattern | Definition | Purpose |
|---|---|---|
| Small burst | 20 orders in about 3 s | Warm-up behaviour |
| Store cut-off peak | 450 orders in about 6–7 s | One order per SPAR store at the same time |
| Large burst | 1,000 orders in about 8–10 s | Stress / peak load |
| Random | 1,000 orders, Poisson arrivals, about 170 per minute | Realistic irregular traffic |
| Steady | 1,000 orders at about 131 per minute (measured) | Even baseline |
| Cold | 1 order, then 99 more, after an idle period (30 minutes to 8 hours) | Cold-start penalty |

*Table 3: Workload Patterns*

The steady runs requested a rate of 170 orders per minute, but the load-test script waited for each upload to finish before pausing, so the measured rate was about 131 orders per minute. The measured rate is reported.

### 3.5 Measurements

- **Performance:** end-to-end latency per order (median, p95, maximum), first-order latency after an idle period, throughput, and the delay at each stage. Timing was recorded in milliseconds, with the test PC’s clock aligned to Azure (to within about ±0.2 s).
- **Reliability:** orders delivered versus orders sent, and failed and retried executions (Application Insights).
- **Cost:** Azure Metrics (execution count, execution units, always-ready units, storage transactions by API name) and the Cost Management export (billed cost by meter).

### 3.6 Cost Projection

The measured cost per order was multiplied by SPAR NL’s reported volume (6,000 to 10,000 orders per day, 30-day month) and compared with the fixed monthly prices of an always-ready instance and of the Premium EP1 plan.

## 4. Literature Review

### 4.1 The Economics of Serverless Computing

Early research presented serverless computing mainly as a way to cut costs. Studying two early adopters of AWS Lambda, Adzic and Chatley (2017) found that moving an application to the Lambda deployment architecture reduced hosting costs by between 66% and 95%. They argue that the billing model also changes how systems are designed. Because billing is proportional to usage rather than reserved capacity, there is no longer an economic reason to bundle different tasks into one service to share capacity. This supports building small, single-purpose functions, which is the approach SPAR NL took. More recent work is more cautious. Practitioner studies suggest that applications with high throughput may not be cost-effective in serverless computing. This suggests that the cost advantage depends on the workload rather than being guaranteed.

### 4.2 Performance and the Cold-start Problem

The main performance weakness of serverless platforms is the cold-start problem. Shahrad et al. (2020) explained that a function starts quickly when its code is ready in memory (a warm start) but must be loaded from persistent storage otherwise (a cold start). Their analysis of the entire Azure Functions production workload found that most functions are invoked very infrequently, but invocation frequencies span an 8-order-of -magnitude range. They also found that 50% of functions have an average execution time under one second, so a cold start lasting several seconds can dominate total response time. Manner et al. (2018) benchmarked cold starts on AWS Lambda and Azure Functions. They showed that programming language, package size, and memory/CPU settings significantly affect cold-start latency. Together, these studies show that serverless performance cannot be separated from configuration choices.

### 4.3 Azure Hosting Options: Balancing Cost and Performance

Cloud providers have responded by offering plans that reduce cold starts at an extra cost. Microsoft’s documentation states that the Azure Functions Premium plan helps avoid cold starts with warm instances, but also that every Premium plan has at least one active (billed) instance at all times. The Premium plan therefore gives up part of the “pay only for what you use” model in exchange for predictable latency. When the plan was launched, Microsoft also released a sample Durable Function that moves a function between the Consumption and Premium plans on a schedule to optimize cost. This shows that the provider itself treats plan selection as a cost–performance trade-off that changes with the workload.

Microsoft has since introduced the Flex Consumption plan, which keeps the pay-per-use model of the Consumption plan but adds optional always-ready instances (Microsoft, n.d.-a). Always-ready instances are billed at a lower baseline rate while idle, plus execution time when they run, and no free grant applies to them (Microsoft, n.d.-b). This gives a middle option between pure pay-per-use hosting and the fixed capacity of the Premium plan.

### 4.4 Serverless Integration in Retail: The SPAR NL Case

The SPAR NL case shows this trade-off in a real retail setting. Working with Microsoft and HSO, SPAR NL built an event-driven, serverless Azure integration platform that connects existing on-premises services and scalable cloud apps. SPAR NL did not pick one plan for everything. It used the Consumption plan for most workloads and the Premium plan for large workloads such as product orders, where extra compute was needed to keep latency low. The platform handles roughly 6,000 to 10,000 order messages per day. The case, however, is a vendor-published success story. It explains what SPAR NL chose but gives no measured data on why that split was cost-effective.

### 4.5 Research Gap

The literature establishes that serverless can greatly reduce costs (Adzic & Chatley, 2017), and that cold starts are a serious performance concern that depends on workload and configuration (Shahrad et al., 2020; Manner et al., 2018). Providers offer pre-warmed plans to address this at a fixed cost. However, few studies measure at what workload level a retail integration pipeline should move from the Consumption plan to the Premium plan. The SPAR NL case shows this decision being made in practice, but without published evidence. Further testing could run the same retail workflow under both plans at different traffic levels to estimate the cost and latency trade-off.

## 5. Findings / Results

### 5.1 Findings from the SPAR NL Case

#### 5.1.1 Hosting Plans

According to the published case, SPAR NL runs most of their workloads on the cost-efficient Consumption plan but some selected workloads on the Premium plan to secure smooth operation without suffering from the cold-start delays (Microsoft, 2023). The published case did not specify how many functions run on each plan, the instance sizes being used, or the platform’s actual monthly cost.

#### 5.1.2 Billing Models

The two plans charge for different things. The Consumption plan bills per execution and per unit of resource consumption, measured in gigabyte-seconds (GB-s), and includes a monthly free grant of 1 million executions and 400,000 GB-s per subscription (Microsoft, 2026c). The Premium plan bills for allocated instances (vCPU and memory) for as long as they are provisioned. Every Premium plan keeps at least one active, billed instance at all times (Microsoft, 2026c). As a result, a Premium plan has a fixed monthly cost even when no messages are processed.

The Flex Consumption plan used in our demo bills differently from the classic Consumption plan. On-demand instances are billed for execution time (GB-s) and number of executions, with a monthly free grant of 250,000 executions and 100,000 GB-s per subscription (Microsoft, n.d.-e). Always-ready instances add a baseline charge for the memory they keep provisioned, even when idle, and no free grant applies to always-ready billing (Microsoft, n.d.-b).

#### 5.1.3 Workload Differences and Hosting Choices

<!-- Review note (group decision): this subsection comes from the earlier section 5.2. The earlier review flagged: Premium billing described as "continuous based on the resources used dynamically" (Premium bills for allocated instances, with at least one always billed); "Azure File Sync" is not part of the SPAR case; "common sense domains" is close to the source wording; citations "(Customer Stories)" are not in APA format. Revise or shorten before submission. -->

SPAR NL uses an event-driven architecture, which means that actions are triggered by specific events, messages are sent and received on a per minute, daily and weekly basis. SPAR NL uses Azure functions to execute one function per task; this ensured a need-based workflow that only did operations as necessary. As well, they use five common sense domains which organize interfaces, they are order interfaces that deal with important orders, the price and articles interfaces that deal with Azure Storage and Point-of-Sale systems, the assortment interfaces that deals with different kinds of products stored, and the generic interfaces which deal with invoices. In addition to the event driven architecture, SPAR NL also uses the pipes and filters architectural pattern. (Customer Stories)

SPAR NL uses two plans to deal with their use of Azure, Consumption and Premium plans. The consumption plan is a plan that uses resources as needed based on event triggers billing only when necessary, whereas the premium plan is meant for constant high-performance workloads in which the billing is continuous based on the resources used dynamically. As well, they use Azure File Sync and Event Grid to have fast access to files and to handle event routing. SPAR NL has orders that are sent on a schedule or on demand, or they may process massive order volumes ranging from approximately between 6000 and 10000 orders daily. It is evident that the consumption plan would be used for the scheduled on-demand orders and that the premium plan would be used for the massive order volumes. The trade-offs here are that if those scheduled/on-demand orders unexpectedly increase in volume, then it would be difficult to handle that workload despite the low cost, on the other hand if daily orders were to be less in volume not consuming many resources, then the costs of running premium plan would become unnecessary for that situation. Though, one significant benefit of the premium plan is the avoidance of cold starts. (Customer Stories)

#### 5.1.4 Scalability and Monitoring in the Case

**Workload patterns.** The case study outlines two primary traffic profiles: 6,000 to 10,000 order messages sent throughout the day, and periodic product-data batches containing several hundred items (Microsoft, 2023).

**Processing stages and scaling.** For product-data synchronization, incoming batch files trigger event-driven integration workflows via storage events, decoupling file ingestion from downstream processing (Microsoft, 2023). Although Azure Functions supports dynamic auto-scaling based on trigger types and hosting plans (Microsoft, 2026c), the published case does not confirm whether SPAR NL configured independent scaling rules for each stage of the pipeline.

**Operational visibility.** Operational improvements are attributed to standardized resource naming and tagging, domain-based interface grouping, and routing event notifications directly to the individuals responsible for the affected workflow (Microsoft, 2023). SPAR NL notes that this structure enabled the team to detect potential issues proactively and usually resolve them the same day (Microsoft, 2023).

**Monitoring capabilities and gaps.** Azure Functions integrates with Azure Monitor for log aggregation, execution metrics, and error diagnostics (Microsoft, 2026b). A future prototype could track cold-start frequency and duration, p95 end-to-end latency, and the number of active instances during busy periods. The published case provides neither these measurements nor a cost breakdown by plan (Microsoft, 2023). Together, these figures would help a retailer assess whether the reduction in delivery time justifies the cost of additional capacity.

### 5.2 Experimental Results

#### 5.2.1 Latency by Arrival Pattern

| Pattern | S1 On demand (median / p95, s) | S2 Always-ready (median / p95, s) |
|---|---|---|
| 20-order burst, first of session | 4.84 / 6.48 (ms1) | 2.17 / 4.96 (ARM1) |
| 20-order burst, following runs | 1.78–2.59 / 3.36–3.81 (ms2–4) | 2.18–2.30 / 3.51–3.97 (ARM2–4) |
| 450-order burst | 5.13 / 6.27 (P1) | 4.54 / 7.00 (ARP1) |
| 1,000-order burst | 7.73–8.52 / 12.59–13.30 (B1–3) | 3.85–12.72 / 6.99–71.51 (ARB1–4)* |
| Random, about 170/min | 1.92 / 3.09 (R1) | 2.05 / 3.19 (ARR1); 2.04 / 3.08 (ARR2) |
| Steady, about 131/min | 1.87 / 2.97 (S1); 1.90 / 2.97 (S2) | 2.15 / 3.13 (ARS1); 2.19 / 3.42 (ARS2) |

*Table 4: End-to-End Latency by Arrival Pattern and Configuration*

\*In ARB3, 452 of 1,000 orders were delayed by 50–70 s at the translate → process stage (see Section 5.2.4).

The function code itself took about 0 ms; almost all latency was spent in the hand-offs between stages (storage write, Event Grid delivery, start of the next function). The arrival pattern mattered more than the volume: the same 1,000 orders had a median latency of about 2 s when spread over several minutes, and about 8 s when sent in a 9-second burst. Under load, the always-ready configuration performed the same as on demand.

![](media/image1.png)

*Figure 2: End-to-End Latency over Time, Random Arrivals (flexR1, On Demand)*

#### 5.2.2 Cold Start and Idle Time

| Run | Configuration | Idle before run | First order (s) | Median / p95 of 100 orders (s) | Slowest (s) |
|---|---|---|---|---|---|
| ARC1 | Always-ready | about 30 min | 5.5 | 2.02 / 5.21 | 5.9 |
| C1 | On demand | about 2 h | 4.8 | 2.20 / 4.80 | 5.2 |
| C2 | On demand | about 8 h (overnight) | 12.5 | 7.13 / 12.86 | 14.6 |
| check1 | On demand | about 4 weeks | 10.9 | 8.71 (5 orders) | 10.9 |

*Table 5: Cold-Start Latency by Idle Time*

After a short idle period (up to about 2 hours), on-demand Flex started about as fast as the always-ready configuration. After a long idle period (overnight or longer), the first seconds of traffic were three to six times slower: in C2, 45 of the 99 follow-up orders took more than 8 s. The slowdown affected all three stages, not only the first function. Always-ready was not tested after a long idle period (see Section 8).

#### 5.2.3 Effect of One Always-Ready Instance

One always-ready instance gave no measurable latency improvement in any of the conditions tested (cold start after a short idle period, small and large bursts, random and steady traffic). It cost 12.38 billion MB-ms (about 12,100 GB-s) of always-ready baseline for about 96 minutes, billed at CA$0.38 in total.

#### 5.2.4 Reliability

All orders were delivered in every run (about 15,400 orders in total across all sessions, 0 missing). This reliability depended on retries: on December 17 (8,635 orders), 55,655 executions failed (translate 5,781; process 49,874) and were retried until they succeeded. In run ARB3, 45% of the orders were delayed by about one minute; all of the delayed orders resumed together about 60 s later. Event Grid recorded no delivery failures, so this delay was not an Event Grid retry; it is consistent with host-level retries of failed executions.

#### 5.2.5 Execution Amplification

| Function | Executions | Failed | Successful | Executions per order |
|---|---|---|---|---|
| validate | 8,635 | 0 | 8,635 | 1.0 |
| translate | 31,686 | 5,781 | 25,905 | 3.7 |
| process | 133,924 | 49,874 | 84,050 | 15.5 |

*Table 6: Executions per Order, December 17 (8,635 Orders)*

| Observation | Source |
|---|---|
| Event Grid delivered 118.7k events with 0 delivery failures; successful executions totalled 118.6k (one run per event) | Event Grid metrics; Application Insights |
| About 297k `PutBlockList` commits for about 118.6k function outputs (about 2.5 per output); the load-test script’s own uploads use a single `PutBlob` | Storage transactions by API name |
| Failures on empty files: `JSONDecodeError: Expecting value: line 1 column 1` (process), `ParseError: no element found: line 1, column 0` (translate) | Application Insights exceptions |
| Failures on superseded versions: 59,569 × HTTP 412 ConditionNotMet (process 52,827; translate 6,742) | Application Insights exceptions |
| About 2.52 million storage transactions (about 292 per order) | Storage transactions |

*Table 7: Evidence for Execution Amplification*

Each function saved its output through the Azure Functions blob output binding, which wrote the file in several steps: an empty version first, then one or more block-list commits. Azure Storage raises a BlobCreated event for each completed write (Microsoft, n.d.-d), so each output produced several events, and each event triggered a full run of the next function. Runs triggered by the empty version failed with parse errors; runs triggered by versions that had already been replaced failed with HTTP 412. Successful runs rewrote their own output, so the duplication compounded downstream (1 → 3.7 → 15.5 runs per order). This is a property of the pipeline design (output bindings and blob-trigger chaining without idempotency checks), not of the hosting plan: the same pattern appeared in both configurations and at every load level.

Figure 3 illustrates this mechanism for one output write and the resulting executions per order.

![](media/amplification.png)

*Figure 3: Execution Amplification: One Output Write, Several Events, Several Runs*

#### 5.2.6 Measured Cost

| Component | Meter(s) | CA$ | Share |
|---|---|---|---|
| Storage: write operations | Hot LRS Write Operations | 7.03 | 74% |
| Storage: other operations | Hot LRS Other Operations | 1.07 | 11% |
| Storage: queue operations | Queue Class 1 and Class 2 Operations | 0.40 | 4% |
| Storage: reads, data stored, index | | 0.16 | 2% |
| Event Grid | Standard Operations | 0.41 | 4% |
| Always-ready | Baseline, execution time, executions | 0.38 | 4% |
| On-demand compute | Execution time, executions | 0.00 (within free grant) | — |
| Log Analytics | Data ingestion | 0.00 | — |
| **Total** | | **≈ 9.45** | |

*Table 8: Billed Cost by Meter, December 2026 to Date (Cost Management Export)*

The December figures cover the always-ready session and the on-demand runs of December 17–18 (CA$0.09 had been billed earlier in December). On-demand usage (31,340 GB-s and 167,730 executions) stayed within the Flex Consumption free grant. The cost per order was about CA$0.001, about 92% of it storage operations. The storage account is billed at hierarchical-namespace rates. The November on-demand session showed the same pattern (Figure 4): CA$6.37 in total, of which CA$6.12 was storage and CA$0.00 was compute.

![](media/image2.png)

*Figure 4: Billed Cost of the November On-Demand Test Session*

#### 5.2.7 Projected Monthly Cost at SPAR NL’s Volume

| Item | 6,000 orders/day | 10,000 orders/day | Applies to |
|---|---|---|---|
| Storage and Event Grid (about CA$0.001 per order) | about CA$180–190 | about CA$300–320 | All plans |
| On-demand compute (above the free grant) | about CA$20–25 | about CA$35–40 | Flex (S1, S2) |
| One always-ready instance (2 GB, full month) | about CA$140 | about CA$140 | S2 only |
| Premium EP1 (one instance) | about CA$230 | about CA$230 | Premium only |

*Table 9: Projected Monthly Cost at SPAR NL’s Reported Volume (Current Pipeline Design)*

Assumptions: a 30-day month; CA$/US$ ≈ 1.43 (implied by the Cost Management export); the current pipeline design. The on-demand compute estimate uses the measured GB-s and executions per order with Microsoft’s example on-demand rates (US$0.000026 per GB-s and US$0.40 per million executions; Microsoft, n.d.-b). The always-ready estimate uses the effective rate derived from our bill (about US$0.000019 per GB-s). [To verify: confirm the Mexico Central rates in the Azure Pricing Calculator.]

With the current design, storage alone costs about as much per month as the Premium plan’s fixed fee, and it is paid on every plan. Removing the execution amplification (about five times fewer runs) would reduce it to roughly CA$35–65 per month.

### 5.3 Summary of Findings

| Dimension | Finding |
|---|---|
| Latency | Driven by arrival pattern and hand-offs, not compute; bursts were about four times slower than spread-out traffic |
| Cold start | Small after a short idle period; first seconds three to six times slower after a long idle period |
| Warm capacity | One always-ready instance gave no measurable benefit in the conditions tested |
| Reliability | 100% delivery, achieved through extensive retries |
| Cost | About 92% storage operations; compute negligible at test volume |
| Configuration | The pipeline design multiplied executions up to 15.5 times and was the main cost driver |

*Table 10: Summary of Findings*

## 6. Analysis & Discussion

### 6.1 Cost and Performance Trade-offs

Warm capacity costs about CA$140 per month (one Flex always-ready instance) or about CA$230 per month (Premium EP1), but in the conditions we tested it produced no measurable latency benefit. The only large latency penalty we observed came after a long idle period (overnight or longer), which affects the first seconds of traffic, for example when stores open in the morning. Storage and event costs are shared by all plans and, with the current pipeline design, exceed the cost difference between the plans.

### 6.2 Event-Driven Architecture

In the context of event-driven architecture, there is decoupling between producers and consumers, which allows for flexibility. Since there is decoupling, data consistency is not always as reliable when events occur. There can be a delay in the reflection of the change on the consumer end from the producer. This separation of data consistency is tolerable for certain workflows, as opposed to others. Since this architecture operates in an asynchronous manner, error handling is not directly achievable and is instead handled with a separate process. Data loss is another problem that can be handled by persisting events that are in the process of delivery. (Microsoft, 2026a)

Our measurements show how these properties affect cost. Event Grid delivers events at least once, and every write raised a new event. Without idempotent processing, the pipeline produced 55,655 failed and retried executions and up to 15.5 times more work per order than necessary. Designing each stage to be safe to repeat (for example, skipping work whose output already exists) is therefore a cost measure as well as a reliability measure (Microsoft, 2026a).

### 6.3 Scalability and Monitoring

Daily order totals alone do not show how quickly messages arrive during peak periods. To understand whether additional capacity would help, a retailer needs to track how long each order takes to reach its destination and where delays occur along the way. For example, if the warehouse system is slow to accept messages, adding more Azure Functions instances may increase costs without getting orders to the warehouse any sooner. Moving integration workloads to Azure can also shift spending from upfront server purchases (CapEx) to ongoing cloud charges (OpEx). For the finance team, this means budgeting for both usage-based charges and the cost of keeping Premium capacity available during quieter periods.

Our data supports this point: latency sat in the storage and Event Grid hand-offs, and one additional warm instance did not reduce it. Monitoring was also what revealed the duplicate processing: Application Insights (executions and exceptions), storage metrics split by API name, and Event Grid delivery metrics together showed where the extra work and cost came from.

### 6.4 When Does Warm Capacity Make Sense?

- **Not for sustained or bursty traffic in this workload.** Performance was limited by hand-offs and scale-out, not by the availability of a warm instance.
- **Possibly for the first orders after long idle periods,** if the business needs those orders to be fast. The cheaper option is a Flex always-ready instance (about 40% cheaper than Premium EP1), although it was not tested after a long idle period.
- **Fix the pipeline design first.** Its cost exceeds the difference between the plans.
- SPAR NL’s choice of Premium for product orders may reflect needs that the case does not describe, such as larger payloads, virtual network access or predictable billing. The published evidence does not show that Premium is needed for latency.

## 7. Recommendations

1. **Remove duplicate processing before paying for a larger plan.** Write each output in a single operation (for example, with the storage SDK’s `upload_blob`), make each stage idempotent (skip the work if the output already exists), and/or filter Event Grid subscriptions to completed writes using the `data.api` field (Microsoft, n.d.-d).
2. **Use a standard storage account without hierarchical namespace** unless Data Lake features are needed, because write operations are billed at different rates.
3. **Default to Flex Consumption on demand.** Add one always-ready instance only if first-order latency after long idle periods matters to the business, and consider enabling it during business hours only.
4. **Consider Premium only for needs not tested here,** such as larger instances, virtual network integration, long-running executions or predictable billing.
5. **Monitor the right metrics:** executions per order, failed executions, storage transactions by API name, Event Grid delivered versus published events, p95 latency, and cost by meter.

## 8. Limitations and Future Work

- Premium EP1 could not be deployed because of the subscription quota, so only its price, not its performance, was included.
- Always-ready was tested only after a short idle period (about 30 minutes), not after a long one.
- Each pattern and configuration was run one to four times, in one region and at different times of day.
- The pipeline was simplified (no SFTP, Logic Apps or external systems), and the orders were small synthetic files.
- The execution amplification inflated absolute costs. Both configurations shared it, so the comparison between them is fair, but the absolute figures are higher than a corrected design would produce.
- Prices for Mexico Central were derived from our bill and Microsoft’s examples, and the CAD conversion is approximate.
- **Future work:** test always-ready after a long idle period; re-run the tests with a corrected pipeline (before and after); test Premium on a subscription with quota; use larger and more realistic payloads.

## 9. Conclusion

For a SPAR-like workload, pay-per-use hosting on the Flex Consumption plan delivered every order, with median latencies of about 2 seconds under normal traffic. Paying for warm capacity (one always-ready instance) did not improve latency in the conditions we tested; the only large penalty appeared after a long idle period. The largest factor in both cost and performance was the pipeline design rather than the hosting plan: duplicate processing multiplied executions up to 15.5 times and made storage operations the main cost. Removing it should come before choosing a more expensive plan. The published SPAR NL case does not provide the evidence behind its plan choice (Microsoft, 2023); our measurements suggest that the choice should depend on idle patterns and business latency requirements, and should be verified with the metrics recommended above.

## 10. References

<!-- Check titles and access dates for the n.d. entries before submission. -->

Adzic, G., & Chatley, R. (2017). Serverless computing: Economic and architectural impact. In *Proceedings of the 2017 11th Joint Meeting on Foundations of Software Engineering (ESEC/FSE ‘17)* (pp. 884–889). ACM. https://doi.org/10.1145/3106237.3117767

Group 5 (CST8912-011). (2026). *CST8912_research* [Computer software]. GitHub. https://github.com/han00163/CST8912_research

Manner, J., Endreß, M., Heckel, T., & Wirtz, G. (2018). Cold start influencing factors in function as a service. In *2018 IEEE/ACM International Conference on Utility and Cloud Computing Companion (UCC Companion)*. IEEE.

Microsoft. (n.d.-a). *Azure Functions Flex Consumption plan hosting*. Microsoft Learn. https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan

Microsoft. (n.d.-b). *Estimating consumption-based costs*. Microsoft Learn. https://learn.microsoft.com/en-us/azure/azure-functions/functions-consumption-costs

Microsoft. (n.d.-c). *Azure Functions Premium plan*. Microsoft Learn. https://learn.microsoft.com/en-us/azure/azure-functions/functions-premium-plan

Microsoft. (n.d.-d). *Azure Blob Storage as an Event Grid source*. Microsoft Learn. https://learn.microsoft.com/en-us/azure/event-grid/event-schema-blob-storage

Microsoft. (n.d.-e). *Azure Functions pricing*. Microsoft Azure. https://azure.microsoft.com/en-us/pricing/details/functions/

Microsoft. (2023, February 22). *SPAR NL readies for the future of retail with Azure Integration Services*. Microsoft Customer Stories. https://www.microsoft.com/en/customers/story/1607488243744944969-spar-nl-readies-future-retail-with-azure-integration-services

Microsoft. (2026a, March 7). *Event-driven architecture style*. Microsoft Learn. https://learn.microsoft.com/en-us/azure/architecture/guide/architecture-styles/event-driven

Microsoft. (2026b, September 15). *Monitor executions in Azure Functions*. Microsoft Learn. https://learn.microsoft.com/en-us/azure/azure-functions/functions-monitoring

Microsoft. (2026c, November 17). *Azure Functions hosting options*. Microsoft Learn. https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale

Shahrad, M., Fonseca, R., Goiri, Í., Chaudhry, G., Batum, P., Cooke, J., Laureano, E., Tresness, C., Russinovich, M., & Bianchini, R. (2020). Serverless in the wild: Characterizing and optimizing the serverless workload at a large cloud provider. In *2020 USENIX Annual Technical Conference (USENIX ATC 20)* (pp. 205–218). USENIX Association.

## 11. Group Work Division Table

<!-- To update for the final report: who wrote which new section, who ran the experiment, who reviewed the data. -->

| Task/Section | Assigned To | Deadline | Specific Tasks |
|---|---|---|---|
| Introduction | David | 2026-12-1 | Introduce serverless computing in retail integration, explain why the group selected SPAR NL, and state the agreed research question and scope. |
| Literature Review | David | 2026-12-1 | Review relevant sources on serverless computing, event-driven integration, and cost and performance trade-offs. Explain how these sources inform the SPAR NL case study and include citations. |
| Research Questions and Methodology | Ellie | 2026-12-1 | Define the research problem and questions. Describe the case study approach, the sources used, and how the group examined cost, performance, and operational needs. |
| Findings & Analysis | 5.1 & 6.1 Business Problem and Azure Architecture - David<br>5.2 & 6.2 Hosting Choices and Cost–Latency Trade-offs - Hussein<br>5.3 & 6.3 Scalability and Monitoring - Ellie | 2026-12-2 | Claim each person’s task and complete it before the deadline. |
| Conclusion | Ellie | 2026-12-2 | Use the group’s findings to answer the research question and explain what the published evidence leaves uncertain about actual costs and response times. |
| Editing & Proofreading | Ellie and David | 2026-12-2 | Ellie: Combine the sections, smooth transitions, standardize formatting, and update the table of contents. David: Review technical claims, diagrams, and citations. Each member proofreads their own section before handing it in. |

*Table 11: Work Breakdown Table*

## Appendix A: Run Log

| Date (Toronto) | Run IDs | Configuration | Notes |
|---|---|---|---|
| Nov 18, 11:54 pm | try1–try4 | On demand | Pilot with whole-second timing; not used in the results |
| Nov 19, 12:30 am–9:40 am | ms1–4, flexB1–3, flexR1, flexS1–2 | On demand | Millisecond timing |
| Dec 17, 8:16 pm | check1 | On demand | Smoke test after about 4 weeks idle |
| Dec 17, 8:26 pm | — | Always-ready **on** (blob = 1) | |
| Dec 17, 9:06–10:00 pm | flexARC1, ARM1–4, ARB1–4, ARP1, ARS1–2, ARR1–2 | Always-ready | 8,635 orders on Dec 17, including check1 |
| Dec 17, 10:03 pm | — | Always-ready **off** | |
| Dec 18, 12:29 am | flexC1, flexP1 | On demand | About 2 h idle before C1 |
| Dec 18, 8:30 am | flexC2 | On demand | About 8 h idle |

*Table A1: Run Log*

Application Insights queries used: failed executions per function (`requests`), exceptions by type and message (`exceptions`), and HTTP status codes of storage failures (`exceptions`, `Azure.RequestFailedException`). [To add: screenshots of the queries and metrics as figures.]
