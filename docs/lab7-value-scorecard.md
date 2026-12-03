# Lab 7: Metrics, Economics and Business Value
 
## 1. Metric Pyramid
 
I chose **Track B, offer generation**, which I tested with Bedrock in Lab 3. The churn model got an AUC of **0.7855**, Precision@10% of **0.7167** and Recall@10% of **0.3258**. The offers scored **0.4352** on faithfulness, **0.3377** on relevance and **0.5083** on context recall.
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

All six links are **Assumed**. I haven't measured the connected metrics for the same customers over the same period, so each row gives the test I'd run to check the link.

| System / adjacent layers | Class | Experiment to validate the link |
|---|---|---|
| Churn: system to output | Assumed | Run the model and check the contact list it produces each day. Confirm that scores arrive on time and the list contains the highest-risk 10%, with no missing scores or duplicate customers. |
| Churn: output to experience | Assumed | Randomly split eligible customers into two groups. Use model targeting for one and days since last purchase for the other, keeping the number of offers and the offer itself the same. Compare delivery and seven-day redemption rates. |
| Churn: experience to business | Assumed | Randomly give some eligible customers an offer and keep a comparison group without an extra offer. Track redemption and compare retention after 90 days to see whether the offers help customers stay. |
| Offer: system to output | Assumed | Try the current and revised retrieval setup on the same customer questions. Have someone review the offers without knowing which version produced them, checking policy accuracy and citations, and compare response times. |
| Offer: output to experience | Assumed | Randomly send personalized or generic offers with the same discount limits and delivery method. Compare seven-day redemption, complaints and opt-outs. |
| Offer: experience to business | Assumed | Follow the personalized and generic offer groups for 90 days. Check whether higher redemption also leads to better retention and more profit after discounts and returns, including customers who never redeem. |

The case says **18% annual churn**, but our training sample shows **22.0% over 90 days**. Annualized that's 1 - 0.78^4 = 62.98%, so the two can't be swapped. I use the case figures for business math and v12 for model performance. For annual retention opportunities, I assume the model catches the same share of leavers in the full customer base as it did in the sample.

## 2. Unit Economics
 
Costs are **usage x published rate**, using Cost Explorer `UsageQuantity` for October, November and December to date 2026. The line-by-line breakdown is in `docs/lab7-cost-model.csv`.

### 2a. Rate-card evidence
 
Pulled December 1, 2026 (`us-east-1`).

```bash
aws pricing get-products --service-code AmazonSageMaker --filters Type=TERM_MATCH,Field=instanceName,Value=ml.t2.medium Type=TERM_MATCH,Field=regionCode,Value=us-east-1 --region us-east-1
aws pricing get-products --service-code AWSGlue --filters Type=TERM_MATCH,Field=regionCode,Value=us-east-1 --region us-east-1
aws pricing get-products --service-code AmazonS3 --filters Type=TERM_MATCH,Field=regionCode,Value=us-east-1 "Type=TERM_MATCH,Field=storageClass,Value=General Purpose" Type=TERM_MATCH,Field=volumeType,Value=Standard --region us-east-1
aws pricing get-products --service-code AmazonCloudWatch --filters Type=TERM_MATCH,Field=regionCode,Value=us-east-1 Type=TERM_MATCH,Field=usagetype,Value=CW:MetricMonitorUsage --region us-east-1
```
 
The Processing rate uses the same command with `Value=ml.m5.large`. For `CW:MetricMonitorUsage` I used the $0.30 tier, since we publish about eleven metrics and the API's default $0.02 is the over-one-million rate. Feature Store uses the handout rates: $0.25 per million reads, $1.25 per million writes and $0.45 per GB-month. Training and the batch comparison use $0.115 per instance-hour as a planning rate.

Bedrock planning rates are $1.10 per million input tokens, $5.50 per million output tokens and $0.02 per million embedding tokens ([Bedrock pricing](https://aws.amazon.com/bedrock/pricing/), read December 1, 2026). The Price List API has no Bedrock output-token prices, so these come from the pricing page.

### 2b. Cost per 1000 predictions - churn model
 
Scoring 2.1M customers daily gives **63M predictions per 30-day month**. The baseline uses two continuously running `ml.t2.medium` instances with a 90/10 traffic split.

- **Pipeline scale factor:** annual transactions = $3.2B x 0.72 / $87 + $3.2B x 0.28 / $112 = **34,482,759**. 
 - We have **163,255 raw transaction rows**, giving **34,482,759 / 163,255 = 211.22x**. I assume the daily job rebuilds the full history and runtime scales with input rows.

- The successful pass used **542 DPU-seconds**; 
- The two recorded failures used **340 DPU-seconds** combined. I scale both observed workloads by 211.22x and 30 daily runs, assuming the same retry overhead. 
- Crawler usage stays at the measured November **0.228111 DPU-hours**. 

So the Shared pipeline cost is **$683.19/month**, allocated equally across three systems.

| Component | Monthly cost for churn (USD) | USD per 1,000 predictions |
|---|---:|---:|
| Persistent inference | 80.64 | 0.001280000 |
| Amortized training | 0.44 | 0.000006922 |
| Online reads | 15.75 | 0.000250000 |
| Allocated ETL + observed retries + crawler | 227.73 | 0.003614744 |
| **Four-component total** | **324.55** | **0.005151666** |

- **Result: $0.005 per 1,000 predictions.** 
- Inference = 2 x 720 x $0.056; reads = 63 x $0.25; pipeline = (542 + 340) / 3600 x 211.22 x 30 x $0.44, plus crawler, divided by three. 
- Each monthly component is divided by 63,000 thousand-prediction units.
- One monthly retrain: (611 billed seconds / 11 completed jobs) x (1,470,000 / 6,999 rows) x (715 / 611 observed retry overhead) / 3600 x the assumed $0.115 replacement rate = **$0.44/month**. 

### 2c. Total platform cost

| Category | Monthly Cost ($) | Stated Assumption |
|---|---:|---|
| Compute (training) | 0.44 | Retrain the churn model once a month at the larger customer size. Use the existing Bedrock models for offers and the agent. |
| Compute (inference) | 80.64 | Keep two churn instances running all month. Pay for Bedrock through token usage, with no separate application server. |
| Data pipeline, storage and transfer | 857.37 | Daily Glue and feature updates including failed jobs; pipeline cost shared across all three systems; feature storage from saved records and November S3 usage; one region, no NAT. |
| Third-party APIs and services (Bedrock) | 4,318.99 | 910,000 offers and 260,400 routine contacts a month, one model call per agent contact; full recorded token usage scaled up, evaluation and embeddings included. |
| Human labor (estimate at $80/hr) | 10,880.00 | One full-time MLOps engineer; 15% of a 160-hour month goes to meetings and general work, leaving 136 hours at $80. |
| Platform and tooling | 4.96 | Keep 11 metrics and 6 alarms, and run monitoring daily. Use the recorded API, logging and CodeBuild usage for the monthly estimate. No extra disk storage is budgeted. |
| **Total** | **16,142.40** | Use a 30-day month and round the costs after adding them up. |

The estimate is **$16,142.40 a month**, or **18.99%** of the **$85,000** budget, leaving **$68,857.60**. Labor is $10,880 of that (about 67%), so staffing decisions matter far more than instance choices. The compute lines together are under $100.

### 2d. Optimization: replace the 24x7 endpoint with Batch Transform
 
We score 2.1M customers once a day but pay for an endpoint that runs around the clock. I would run the daily scoring as **SageMaker Batch Transform** instead, which bills only while the job runs.

- **Current:** 2 instances x 720 hours x $0.056 = **$80.64 a month**.
- **Optimized:** one `ml.m5.large` job per day. At 4.1 ms per row, 2.1M x 4.1 ms = 2.39 hours a day, or 71.75 hours a month x $0.115 = **$8.25**. I didn't pull the Batch Transform rate, so this uses the hosting rate.
- **Saving:** **$72.39 a month, 89.8%** of endpoint compute. The monthly total becomes **$16,070.01**.

**Tradeoff:** scores arrive after the daily job instead of on demand, which changes two of the Lab 6 SLOs and leaves two intact:

- **Availability (99.5% over 30 days):** changes. It becomes a deadline for publishing daily scores, with retries for failed jobs.
- **Latency (p95 under 20 ms):** changes. It becomes a batch completion target; the estimated job takes 2.39 hours.
- **Quality (recall at 10% of at least 0.25):** survives. The measured result is 0.3258.
- **Fairness (tier gap of no more than 10 points):** survives, but the current 13.32-point gap is over the limit.

Batch scoring also means comparing model versions before publishing scores, and the service agent can't get immediate scores.
 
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

Probably not. Going from 18% to 14% churn means keeping 84,000 more customers a year (4% of 2.1M). The program contacts the 210,000 customers most likely to leave and, if the test results carry over, reaches about 123,000 who would otherwise go. 84,000 / 123,000 means the offers would need to keep about 68% of them, which is a lot to ask.

For scale, a [randomized telecom study](https://pubsonline.informs.org/doi/10.1287/mksc.2018.1099) found outreach prevented about 11% of expected customer losses. Retail may differ, but at that rate annual loss lands near 17.35%. Reaching 14% would take better offers, sharper targeting or a bigger contact list, and a trial would show which one matters most.

At $16,142.40 a month (about 19% of budget), there's room for a limited trial before we decide on expansion.

### Attribution

Use a **randomized holdout**: a randomly chosen group that gets no extra offer, compared with a group chosen by the AI and a group chosen by the current days-since-last-purchase list. Keep contact budgets equal and compare 90-day retention and profit across everyone assigned. Test personalized against generic offers separately. Confidence is **Low** until we've measured the retention effect and offer costs.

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
| 7. Counterfactual | Without AI targeting, marketing ranks eligible customers by days since last purchase and sends a generic 20% offer to the top 10%, excluding opted-out customers. The no-additional-offer group keeps getting ordinary service and scheduled campaigns. |
| 8. Measurement window | Four weekly cohorts, each followed for 90 days plus 7 days for late transactions and returns (at least 118 calendar days from first enrollment). Report completed cohorts only, so nothing is reported before the outcome exists. |
| 9. Time to observe outcome | 90 days after assignment, plus 7 days to reconcile transactions and returns. Seven-day redemption can be checked earlier, but retention needs the full follow-up. |
| 10. Confidence level | Low. Testing supports the customer ranking, but the retention effect needs a randomized experiment. Report 95% confidence intervals. |
| 11. Known confounders | Seasonality, other promotions, stock availability, delivery failures, loyalty-tier mix, overlapping campaigns and purchases brought forward by discounts. Balance groups through random assignment and track campaign exposure. |
| 12. Financial conversion logic | Additional retained customers = retention-rate difference x assigned customers. Gross value = additional retained customers x $340. Subtract discounts, contact costs and platform costs for net value. Count each customer once and validate the annual effect before extending the 90-day result. |
| 13. Metric owner and review cadence | Maya Chen (CDO) owns retention results, David Park (VP Marketing) owns campaigns, and Robert Hess (CFO) reviews financial value. Review campaign metrics weekly, completed retention cohorts monthly and investment decisions quarterly. |

## 5. Measurement Reflection

The weakest link in the churn pyramid is seven-day redemption to 90-day retention. Someone who redeems an offer might have stayed anyway, so redemption alone doesn't tell us the offer worked. I'd test it by randomly giving eligible customers the same offer or no extra offer, balanced by loyalty tier and channel, then comparing 90-day retention across everyone assigned, including people who never redeem. A power sketch for a 3-point lift at 80% power comes to about 4,400 customers per group, so I'd enroll 4,500 per group over four weeks and follow them for 90 days plus a week for returns. It counts as a success if the lower end of the 95% interval is above zero and profit is still positive after costs.

The second weak link is in the offer pyramid, from higher personalized redemption to more profit per assigned customer. A discount can lift redemption and still cut margin. I'd compare approved personalized and generic offers with the same discount limits and channels, on the same timeline. Treating a $5 difference as worth caring about, that takes about 1,000 customers per group, so I'd use 1,100. Success means the lower bound is above zero and complaints stay within half a point of control.

The business-outcome layer is the least observed. We can't yet connect assignments, delivered offers, redemptions, costs and purchases to the final retention label. Adding assignment IDs and transaction joins to the reporting pipeline would take about two engineering weeks. Until then the dashboard can only show early engagement, not retention.
