<div align="center">

<img src="assets/banner.png" alt="Website Visits to Email Queue" width="100%">

<br>

<img src="https://img.shields.io/badge/Microsoft%20Fabric-0F6CBD" alt="Microsoft Fabric"> <img src="https://img.shields.io/badge/BigQuery-669DF6?logo=googlebigquery&logoColor=white" alt="BigQuery"> <img src="https://img.shields.io/badge/GA4-E37400?logo=googleanalytics&logoColor=white" alt="Google Analytics 4"> <img src="https://img.shields.io/badge/PySpark-E25A1C?logo=apachespark&logoColor=white" alt="PySpark"> <img src="https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white" alt="MySQL">

<sub>Case study 05 of 06 · Maintained with my team · by <a href="https://github.com/Data2Subhash">Subhash B</a></sub>

</div>

---

## The problem

> Marketing wanted each new sign-up to get emails that match what they actually did on the website.

## What I built

1. Reads raw GA4 events from BigQuery.
2. Ties anonymous visits to the logged-in learner.
3. Joins them with learner data from the lakehouse.
4. Builds a daily queue on a 5-step path. Buyers drop out. The email tool reads the queue.

## Architecture

<p align="center"><img src="assets/architecture.png" alt="Architecture sketch of Website Visits to Email Queue" width="100%"></p>

<details>
<summary><b>Text version of the flow</b></summary>

```mermaid
flowchart LR
  GA[GA4 events in BigQuery] -->|flattened| F[(Flat events)]
  F --> ID[Tie visits to learner]
  LH[(Lakehouse learner data)] --> ID
  ID --> Q[(Daily queue, 5-step path)] --> E[Email tool]
```

</details>

## Key decisions

| Decision | Why |
|:---|:---|
| **Follow the newest day** | GA4 lands 1 to 2 days late, so the load follows the latest day that exists. |
| **Flatten in the query** | Nested event data is flattened in BigQuery, so Fabric gets a flat table. |
| **Unique key** | Learner + email type means the same email is never queued twice. |

## What I learned

> 💡 Next fixes I have planned: retries with a row-count check before loading, and a short lookback window for late events.

## Read the full case study

📄 [Two-page case study (PDF)](case-study.pdf)

---

### About this repo

This pipeline runs in production at work, so **the code and data stay private**. This repo shares the design: the problem, the architecture, the decisions and what I learned. Details are simplified and no company data is shown.

**More pipelines:** [Checkout Recovery Pipeline](https://github.com/Data2Subhash/checkout-recovery-pipeline) · [Learner Lakehouse](https://github.com/Data2Subhash/learner-lakehouse) · [Hourly Payments Pipeline](https://github.com/Data2Subhash/hourly-payments-pipeline) · [Ad Spend: Meta + Google](https://github.com/Data2Subhash/ad-spend-meta-google) · [Sales Calls to Call-back List](https://github.com/Data2Subhash/sales-call-insights)

<div align="center">

<br>

<a href="https://www.linkedin.com/in/subhash-bala/"><img src="https://img.shields.io/badge/LinkedIn-Subhash%20B-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="https://github.com/Data2Subhash"><img src="https://img.shields.io/badge/GitHub-Data2Subhash-181717?logo=github&logoColor=white" alt="GitHub"></a>

<sub>Write-up and diagrams © 2026 Subhash B</sub>

</div>
