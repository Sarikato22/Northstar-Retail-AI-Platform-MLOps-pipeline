# Lab 7: Metrics, Economics and Business Value
 
## 1. Metric Pyramid
 
I chose **Track B, offer generation**, tested with Bedrock in Lab 3;
The churn model achieved an AUC of **0.7855**, Precision@10% of **0.7167** and Recall@10% of **0.3258**. The offer evaluation scored **0.4352** for faithfulness, **0.3377** for relevance and **0.5083** for context recall. The tables use these results and proposed operating thresholds.

### Churn prediction
 
| Layer / metric | Calculation and current evidence | Owner | Update | Threshold and decision |
|---|---|---|---|---|
| Model/system: ranking quality | Churners in the highest-risk 10% / all churners; **0.3258** (v12, held out) | Maya Chen, CDO | Weekly, matured cohort | Below 0.25 (Lab 6 SLO): freeze promotion and investigate |
| Model/system: loyalty-tier gap | Highest minus lowest tier value of the same measure; **13.32 points** | Maya Chen, CDO | Weekly | Above 10 points (Lab 6 SLO): block expansion and review tier features. **Currently breached** |
| Model/system: response latency | p95 `ModelLatency` / 1000 converts microseconds to milliseconds; handout reference ~4.1 ms | James Wu, VP Technology | Per minute; 30-day SLO | 5% or more of requests slower than 20 ms or failed: freeze promotions |
| Output: valid score coverage | Distinct eligible customers with a finite score in [0,1] / eligible customers | James Wu, VP Technology | Daily | Below 99.5%: block campaign export and repair scoring |
| Output: contact-list size | Unique eligible customers in the ranked top 10% / eligible scored customers; target 10% | David Park, VP Marketing | Every campaign | Above 10% or any duplicate: block export and rebuild the selection |
| Experience: delivery rate | Unique delivered offers / assigned eligible contacts | David Park, VP Marketing | Daily | Below 95%: stop expansion and repair contact channels |
| Experience: seven-day redemption | Unique redeemers within 7 days / delivered offers; case generic baseline 6% | David Park, VP Marketing | Weekly, after 7-day maturity | Below 6%: review the offer and targeting |
| Business: incremental 90-day retention | Retained fraction in assigned treatment minus control, intention-to-treat | Maya Chen, CDO | Monthly, after 90-day maturity | Lower 95% bound at or below 0: hold expansion |
| Business: net retained-customer value | Incremental retained customers x case $340 minus incentives, contact costs and allocated platform expense | Robert Hess, CFO | Quarterly, matured cohorts | Lower bound on net value at or below 0: redesign before funding expansion |
 
### Offer generation
 
| Layer / metric | Calculation and current evidence | Owner | Update | Threshold and decision |
|---|---|---|---|---|
| Model/system: supported claims | Mean RAGAS faithfulness score on saved evaluation cases = 0.4352 | Maya Chen, CDO | Each prompt release | Below proposed 0.80: review offers manually before sending |
| Model/system: response time | p95 time from request to completed offer | James Wu, VP Technology | Per minute | Above 2 seconds: use an approved generic offer and investigate |
| Output: policy compliance | Offers passing deterministic entitlement, discount-cap and opt-out checks / generated offers; unmeasured | Sarah Okafor, Chief Privacy Officer | Every offer; daily audit | Any known violation: block the offer and page the owner |
| Output: citation coverage | Offers whose entitlement and discount cite the correct current policy section / audited offers | Sarah Okafor, Chief Privacy Officer | Weekly blinded audit | Below proposed 99%: hold prompt release and repair retrieval |
| Experience: offer redemption | Unique redeemers within 7 days / delivered offers; generic baseline 6%, personalized target 12% | David Park, VP Marketing | Weekly, matured sends | Below 12%: keep the experiment limited and inspect discount and channel mix |
| Experience: complaint/opt-out rate | Customers complaining or opting out within 7 days / delivered offers | Priya Nair, VP Customer Experience | Weekly | Treatment exceeds control by more than 0.5 point: pause the test |
| Business: incremental contribution per assigned offer | Treatment minus control mean 90-day contribution after discounts, returns, COGS and sending cost | Robert Hess, CFO | Monthly, matured cohorts | Lower 95% bound at or below 0: hold expansion |
| Business: incremental 90-day retention | Personalized minus generic retained fraction for randomized, equally eligible recipients | Maya Chen, CDO | Monthly, after 90 days | Negative effect or interval including zero: do not claim a retention benefit |
 
### Adjacent-layer links and experiments

All six links are **Assumed**. I have not measured the connected metrics for the same customers over the same period. These are the tests I would use to validate them.

| System / adjacent layers | Class | Experiment to validate the link |
|---|---|---|
| Churn: system to output | Assumed | Run the model and check the contact list it produces each day. Confirm that scores arrive on time and the list contains the highest-risk 10%, with no missing scores or duplicate customers. |
| Churn: output to experience | Assumed | Randomly split eligible customers into two groups. Use model targeting for one and days since last purchase for the other, keeping the number of offers and the offer itself the same. Compare delivery and seven-day redemption rates. |
| Churn: experience to business | Assumed | Randomly give some eligible customers an offer and keep a comparison group without an extra offer. Track redemption and compare retention after 90 days to see whether the offers help customers stay. |
| Offer: system to output | Assumed | Try the current and revised retrieval setup on the same customer questions. Have someone review the offers without knowing which version produced them, checking policy accuracy and citations, and compare response times. |
| Offer: output to experience | Assumed | Randomly send personalized or generic offers with the same discount limits and delivery method. Compare seven-day redemption, complaints and opt-outs. |
| Offer: experience to business | Assumed | Follow the personalized and generic offer groups for 90 days. Check whether higher redemption also leads to better retention and more profit after discounts and returns, including customers who never redeem. |

The case uses **18% annual churn**, while the training sample has **22.0% churn over 90 days**. Annualizing the sample gives 1 - 0.78^4 = 62.98%, so the two rates cannot be used interchangeably. I use the case figures for business calculations and v12 results for model performance. To estimate annual retention opportunities, I assume the model captures the same share of customers who leave in the full customer base as it does in the sample.
 
## 2. Unit Economics
 
I calculate costs as **usage x published rate**, using Cost Explorer's `UsageQuantity` reports for October, November and December-to-date 2026. The reports are saved in `docs/lab7-evidence`; the cost breakdown is in `docs/lab7-cost-model.csv`.
 
### 2a. Rate-card evidence
 
Retrieved in `us-east-1` on **December 1, 2026**.

```bash
aws pricing get-products --service-code AmazonSageMaker --filters Type=TERM_MATCH,Field=instanceName,Value=ml.t2.medium Type=TERM_MATCH,Field=regionCode,Value=us-east-1 --region us-east-1
aws pricing get-products --service-code AWSGlue --filters Type=TERM_MATCH,Field=regionCode,Value=us-east-1 --region us-east-1
aws pricing get-products --service-code AmazonS3 --filters Type=TERM_MATCH,Field=regionCode,Value=us-east-1 "Type=TERM_MATCH,Field=storageClass,Value=General Purpose" Type=TERM_MATCH,Field=volumeType,Value=Standard --region us-east-1
aws pricing get-products --service-code AmazonCloudWatch --filters Type=TERM_MATCH,Field=regionCode,Value=us-east-1 Type=TERM_MATCH,Field=usagetype,Value=CW:MetricMonitorUsage --region us-east-1
```
 
The Processing rate uses the first command with `Value=ml.m5.large`.

| Selected usage type | Returned description (verbatim) | Unit | USD rate |
|---|---|---|---:|
| `USE1-Host:ml.t2.medium` | $0.056 per Hosting ml.t2.medium hour in US East (N. Virginia) | Hrs | 0.056 |
| `USE1-ETL-DPU-Hour` | $0.44 per Data Processing Unit-Hour for AWS Glue ETL job | DPU-Hour | 0.44 |
| `USE1-Crawler-DPU-Hour` | $0.44 per Data Processing Unit-Hour for AWS Glue crawler | DPU-Hour | 0.44 |
| `TimedStorage-ByteHrs` | $0.023 per GB - first 50 TB / month of storage used | GB-Mo | 0.023 |
| `CW:MetricMonitorUsage` | $0.30 per metric-month for the first 10,000 metrics - US East (Northern Virginia) | Metrics | 0.30 |
| Processing `ml.m5.large` | $0.115 per Processing ml.m5.large hour in US East (N. Virginia) | Hrs | 0.115 |
 
Feature Store uses the handout rates: $0.25 per million reads, $1.25 per million writes and $0.45 per GB-month. Training and the batch comparison use $0.115 per instance-hour as a planning rate.

Bedrock planning rates are $1.10 per million input tokens, $5.50 per million output tokens and $0.02 per million embedding tokens ([Bedrock pricing](https://aws.amazon.com/bedrock/pricing/), December 1, 2026).

### 2b. Four-component churn prediction cost
 
Scoring 2.1M customers daily gives **63M predictions per 30-day month**. The baseline uses two continuously running `ml.t2.medium` instances with a 90/10 traffic split.

**Pipeline scale factor:** annual transactions = $3.2B x 0.72 / $87 + $3.2B x 0.28 / $112 = **34,482,759**. The measured pass read **163,255 raw transaction rows**, giving **34,482,759 / 163,255 = 211.22x**. I assume the daily job rebuilds the full history and runtime scales with input rows.

The successful pass used **542 DPU-seconds**; the two recorded failures used **340 DPU-seconds** combined. I scale both observed workloads by 211.22x and 30 daily runs, assuming the same retry overhead. Crawler usage stays at the measured November **0.228111 DPU-hours**. Shared pipeline cost is **$683.19/month**, allocated equally across three systems.

| Component | Monthly cost for churn (USD) | USD per 1,000 predictions |
|---|---:|---:|
| Persistent inference | 80.64 | 0.001280000 |
| Amortized training | 0.44 | 0.000006922 |
| Online reads | 15.75 | 0.000250000 |
| Allocated ETL + observed retries + crawler | 227.73 | 0.003614744 |
| **Four-component total** | **324.55** | **0.005151666** |

**Result: $0.005 per 1,000 predictions.** Inference = 2 x 720 x $0.056; reads = 63 x $0.25; pipeline = (542 + 340) / 3600 x 211.22 x 30 x $0.44, plus crawler, divided by three. Each monthly component is divided by 63,000 thousand-prediction units.

Training assumes one monthly retrain: (611 billed seconds / 11 completed jobs) x (1,470,000 / 6,999 rows) x (715 / 611 observed retry overhead) / 3600 x the assumed $0.115 replacement rate = **$0.44/month**. It contributes little per prediction because it is spread over 63M predictions. These linear production projections have not been load-tested.

### 2c. Six-category monthly platform estimate

| Category | Supported monthly subtotal (USD) | Basis and remaining gaps |
|---|---:|---|
| Compute (training) | 0.44 | Monthly retrain scaled from measured billed training time; no offer/agent fine-tuning |
| Compute (inference) | 80.64 | Two churn instances; offer/agent serving compute MISSING |
| Data pipeline, storage and transfer | 857.37 | Scaled Glue, reads, writes and feature-record storage proxy; S3 uses measured November operational baseline; production storage growth remains unmeasured |
| Third-party APIs and services (Bedrock) | 4,318.99 | 910000 offers and 260400 routine contacts/month; both use measured mixed Claude token averages as proxies; one agent call/contact; scaled Titan usage included |
| Human labor | 10,880.00 | 136 direct-work hours x $80: a 160-hour month less 15% meetings/general overhead, assumed |
| Platform and tooling | 4.96 | 11 metrics, 6 alarms, daily monitoring; measured API, logs and CodeBuild operational baseline; attached-volume costs not included |
| **Known subtotal** | **16,142.40** | **Full platform total: MISSING** |

The supported subtotal is **$16,142.40/month**, or **18.99%** of the **$85,000** budget. This is a partial estimate; it does not establish the remaining budget or the full cost of all three systems. MISSING costs are excluded, not treated as zero. Totals use unrounded calculations.

For offers, the measured Claude average is **1,811.93 input and 307.73 output tokens per call**, across **119 generation and evaluation calls**. I use it as a proxy for 210,000 offers a week x 52 / 12 = **910,000 offers/month**; offer-only token averages are MISSING. Feature Store used **19,998 write units for 9,999 customers**, or **2 units/customer**. Monitoring runs lasted **123.954 and 123.917 seconds**; one daily run at their mean uses **1.032796 hours/month**, priced at $0.05/hour for `ml.t3.medium` ([AWS pricing](https://aws.amazon.com/sagemaker/ai/pricing/), accessed December 2, 2026).

For embeddings, I scale the entire measured Titan workload, including indexing and searches: **34,732 tokens x (910,000 / 119) = 265,597,647 tokens/month**. At the assumed **$0.02 per million tokens**, that is **$5.31/month**. This uses the same call-volume proxy as the Claude estimate and assumes the lab's indexing, search and evaluation mix carries over; the 119 calls are not an observed count of customer offers. Reusing the policy index more often could reduce this estimate.

For the service agent, the case gives **14,000 contacts/day x 62% routine x 30 = 260,400 routine contacts/month**. I assume each routine contact receives one Claude call, including contacts later escalated. Using the same combined measured token averages as a proxy gives **471.827294 million input tokens** and **80.133176 million output tokens**, costing **$959.74/month**. These are estimated agent tokens, not isolated agent measurements; multiple turns or tool calls would increase the cost.

S3 and operational logging now use the measured November baseline: **0.0046039755 GB-month** S3 storage, **518 Tier 1 requests**, **1,982 Tier 2 requests**, **359 CloudWatch requests**, and **0.0042592146 GB** standard log ingestion. Reusing these quantities without production scaling is a planning assumption, not a production measurement. The backup separately records **101 objects totaling 39,498,405 bytes**; that snapshot is not a monthly storage average and is not added as another storage charge.

CodeBuild has **100 measured build-minutes** in October on Linux `general1.medium`. The verified Price List rate is **$0.01/minute**, giving **$1.00** before credits. I reuse that observed monthly build workload as the planning baseline.

Feature storage is estimated from the recovered records: their reconstructed compact JSON averages **987.86 bytes/customer**. Using that as an online-storage sizing proxy gives **2.074513 GB** for 2.1M customers, or **$0.93/month** at $0.45/GB-month. This assumes one latest record per customer and a full month of storage. The proxy includes JSON formatting rather than AWS internal encoding; it is an estimate, not an observed billed size. The archived feature Parquet is **315,289 bytes** and the archived offline-store objects total **977,520 bytes**; those compressed S3 sizes are not substituted for online-store bytes.

The offer code calls managed Bedrock, whose model serving is covered by token charges; there is no separate deployed offer-model instance. Churn's two `ml.t2.medium` instances are included above. The remaining compute gap concerns a future application calling Bedrock, not the model's hosting rate. The scenario keeps same-region traffic without NAT; additional production storage growth and networking charges are not established by the evidence.

### 2d. Optimization: replace the 24x7 endpoint with Batch Transform
 
The platform scores 2.1M customers once a day but pays for a real-time endpoint around the clock. I would run the daily scoring as **SageMaker Batch Transform**, billed only while the job runs.
 
- **Current:** 2 instances x 720 hours x $0.056 = **$80.64 a month**.
- **Optimized:** one `ml.m5.large` job per day. Assuming 4.1 ms per row, 2.1M x 4.1 ms = 2.39 hours a day, 71.75 hours a month x $0.115 = **$8.25**. The Batch Transform SKU was not pulled, so I assume the hosting rate.
- **Saving:** **$72.39 a month, 89.8%** of endpoint compute. The supported subtotal becomes **$16,070.01**; the full optimized platform total is MISSING.
 
**Tradeoff:** scores become available after the daily job finishes, rather than on demand. This changes the availability and latency SLOs:
 
| Lab 6 SLO | After the change |
|---|---|
| Availability, 99.5% of requests over 30 days | **Replace with a completion deadline.** Track whether daily scores are published on time, with retries for failed jobs. |
| Latency, p95 under 20 ms | **Replace with job duration.** The runtime estimate is 2.39 hours. |
| Quality, recall at 10% of 0.25 or more | **Still applies.** Measured quality is 0.3258. |
| Fairness, tier gap of 10 points or less | **Still applies, but currently fails.** The measured gap is 13.32 points. |
 
Batch scoring also requires comparing model versions before publishing scores, and it cannot serve immediate requests from the service agent.
 
## 3. Executive Value Scorecard

## NorthStar AI Platform - Q4 2026 Value Scorecard

Prepared for Maya Chen, CDO, and Robert Hess, CFO. December 2, 2026.

### Platform Summary

NorthStar uses customer-risk scoring, personalized offers and a service agent to improve retention and reduce routine support work. The platform addresses an estimated $128.5M in customer lifetime value lost each year.

### Systems in Production

| System | Business Metric | Current Performance | vs. Target | Status |
|---|---|---|---|---|
| Churn Prediction | Annual customer loss | 18% case baseline; the contact list identifies about 33 of every 100 customers who later leave | Reducing losses to 14% requires saving 68.2% of likely leavers reached | Action Required |
| Personalized Offers | Redemption and profit per offer | 6% generic-offer redemption; personalized results still need testing | 12% redemption and positive profit per offer | Watch |

### Can We Hit the Stated Target?

**The current plan does not support the 14% goal.** Moving 2.1M customers from 18% to 14% annual loss requires **84,000 additional customers retained**. The program contacts 210,000 customers and, assuming test performance carries over, reaches about **123,152** of the 378,000 customers expected to leave. It must therefore save **84,000 / 123,152 = 68.2%** of those likely leavers, or **40% of everyone contacted**.

A randomized telecom study found outreach reduced losses by 1.9 points from a 17.2% baseline, about **11% of likely leavers** ([Godinho de Matos, Ferreira et al.](https://pubsonline.informs.org/doi/10.1287/mksc.2018.1099), accessed December 2, 2026). Using that as a comparison, rather than a retail forecast, gives **13,547 customers saved**, annual losses of about **17.35%**, and **$4.61M** in gross lifetime value. To reach the original goal, a 25% save rate would require reaching 88.9% of likely leavers; a 40% save rate would require reaching 55.6%. Both require reaching more customers than the current targeting achieves; improving offers alone would not close the gap.

The supported operating-cost subtotal is **$16,142.40 a month**, including estimated service-agent usage. Application compute and production storage growth still need sizing before a reliable break-even claim can be made.

### Attribution

Use a **randomized holdout experiment** comparing AI targeting, the existing days-since-last-purchase list, and no additional offer. Keep contact budgets equal and compare 90-day retention and profit across all assigned customers. Test personalized versus generic offers separately. Confidence is **Low** until the experiment establishes the retention effect and offer costs.

### Investment Recommendation

| System | Recommendation | Rationale |
|---|---|---|
| Churn Prediction | Hold | Run a limited trial, reset the retention target and address the performance gap across loyalty tiers before expanding. |
| Personalized Offers | Redesign | Improve policy accuracy and test approved offers against generic offers before wider use. |

### Open Questions

- How much do offers improve retention after discounts and campaign costs? Test offers against a holdout group.
- Does personalization improve profit? Compare personalized and generic offers at equal budgets.
- Can targeting work equally well across loyalty tiers? Evaluate the revised model by tier.

## 4. Value Methodology Note

### Value Methodology Note: Churn Prediction and Retention Targeting

| Field | Value |
|---|---|
| 1. System name | NorthStar churn prediction and retention targeting, using registry v12. |
| 2. Business objective | Reduce annual customer loss from 18% toward 14% while earning more than the program costs. |
| 3. Value dimension | Revenue: preserve customer lifetime value. |
| 4. Primary metric | Additional 90-day retention: retained customers / assigned customers in the AI group, minus the same rate in the comparison group. Include everyone assigned, even if they do not redeem an offer. |
| 5. Guardrail metrics | Loyalty-tier recall gap no greater than 10 percentage points; complaint and opt-out rates no more than 0.5 point above control; positive contribution after offer costs; no policy or consent violations. The current tier gap is 13.32 points. |
| 6. Attribution method | Randomly assign customers to AI targeting, recency targeting or no additional offer, balancing loyalty tier, channel and purchase history. Use the same 10% contact budget for both targeting groups and keep assignments fixed. |
| 7. Counterfactual | Without AI targeting, marketing ranks eligible customers by days since their last purchase and sends a generic 20% offer to the top 10%. Exclude opted-out customers. This is the proposed comparison rule for the case. The no-additional-offer group continues receiving ordinary service and scheduled campaigns. |
| 8. Measurement window | Enroll four weekly cohorts and follow each for 90 days. Allow at least 118 calendar days from first enrollment, plus 7 days for late transactions and returns. Report only cohorts that have completed follow-up. |
| 9. Time to observe outcome | 90 days after assignment, plus 7 days to reconcile transactions and returns. Seven-day redemption can be checked earlier, but retention needs the full follow-up. |
| 10. Confidence level | Low. Model testing supports customer ranking, but the retention effect needs a randomized experiment. Report 95% confidence intervals for the experiment's results. |
| 11. Known confounders | Seasonality, other promotions, stock availability, delivery failures, loyalty-tier mix, overlapping campaigns and purchases brought forward by discounts. Balance groups through random assignment and track campaign exposure. |
| 12. Financial conversion logic | Additional retained customers = retention-rate difference x assigned customers. Gross value = additional retained customers x $340. Subtract discounts, contact costs and platform costs for net value. Count each customer once and validate the annual effect before extending the 90-day result. |
| 13. Metric owner and review cadence | Maya Chen (CDO) owns retention results, David Park (VP Marketing) owns campaigns, and Robert Hess (CFO) reviews financial value. Review campaign metrics weekly, completed retention cohorts monthly and investment decisions quarterly. |

## 5. Measurement Reflection

The first weak assumption is the link from **seven-day offer redemption to additional 90-day retention** in the churn pyramid. Someone who redeems an offer may have stayed anyway. I would randomly assign eligible customers to receive the same offer or no extra offer, balancing loyalty tier and channel. The main measure would be the difference in 90-day retention across everyone assigned, including people who never redeem. Using a conservative variance of 0.25, detecting a 3-point improvement at 80% power and 5% significance needs 2(1.96 + 0.84)^2 x 0.25 / 0.03^2 = 4,356 customers per group. I would enroll **4,500 per group** over four weeks, follow each customer for 90 days and allow 7 days for returns. Success requires a positive lower 95% confidence bound and positive profit after costs.

The second weak assumption is that **personalized-offer redemption increases profit per assigned customer**. A discount can raise redemption while reducing margin. I would compare approved personalized and generic offers among eligible customers, keeping discount limits and channels equal. Assuming a $40 standard deviation and a worthwhile $5 difference, the sample calculation is 2(1.96 + 0.84)^2 x 40^2 / 5^2 = **1,004 per group**. I would use 1,100 per group on the same timeline, measuring contribution after discounts and returns. Success requires a positive lower confidence bound and complaints within 0.5 point of control.

The **business-outcome layer** needs the most work. I need to connect customer assignments, delivered offers, redemptions, costs and purchases to the final retention label. Adding assignment IDs and transaction joins to the reporting pipeline would take about two engineering weeks. The dashboard could then show early engagement while waiting for the full 90-day retention results.

---

**Teardown:** the December 2, 2026 sweep found no remaining resources in the checked classes across 17 enabled regions. Sources: `docs/lab7-evidence/packet-2026-12-02/all-region-sweep.csv` and `docs/lab6-teardown-output.txt`.
