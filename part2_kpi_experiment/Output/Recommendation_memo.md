The company tested a new onboarding and activation campaign to determine whether it should replace the existing onboarding experience.

The decision affects product,growth,customer success,leadership,and future user. Success will primarily be measured through improvements in paid conversion and early user engagement. Secondary metrics include onboarding completion, trail starts, and 30-day revenue.

Potential risks include increased support burden and refund requests, so guardrail metrics must be monitored.

A rollout recommendation should be based on statistically significant evidence showing that the treatment improves business outcomes without creating unacceptable customer experience or operational risks.

# Guardrail Metrics Analysis

## Purpose

While the Treatment group achieved a statistically significant improvement in Paid Conversion Rate (6.99% versus 3.17% in the Control group), the final business recommendation should consider additional metrics beyond the primary success metric. Guardrail metrics were analyzed to ensure that the treatment did not create unintended negative impacts on user experience or business performance.

---

## Guardrail Metric 1: Refund Rate

| Metric      | Control | Treatment |                  Change |
| ----------- | ------: | --------: | ----------------------: |
| Refund Rate |   0.00% |     0.42% | +0.42 percentage points |

### Finding

The Treatment group recorded a slightly higher Refund Rate compared to the Control group.

### Risk Assessment

Although the refund rate increased, the overall level remains very low. This suggests that only a small proportion of users requested refunds after experiencing the treatment. At the current level, the increase does not represent a significant business concern but should be monitored following implementation.

---

## Guardrail Metric 2: Support Ticket Rate

| Metric              | Control | Treatment |                  Change |
| ------------------- | ------: | --------: | ----------------------: |
| Support Ticket Rate |   9.24% |    16.08% | +6.84 percentage points |

### Finding

The Treatment group generated a higher Support Ticket Rate than the Control group.

### Risk Assessment

This is the most notable risk identified during the experiment. The increase in support requests may indicate that some users encountered challenges or required additional assistance while navigating the new onboarding experience. Further investigation into user feedback and onboarding interactions is recommended to identify opportunities for improvement and reduce support dependency.

---

## Guardrail Metric 3: Average Engagement Score

| Metric                   | Control | Treatment | Change |
| ------------------------ | ------: | --------: | -----: |
| Average Engagement Score |   57.03 |     62.93 |  +5.90 |

### Finding

Users exposed to the Treatment experience demonstrated higher engagement levels than those in the Control group.

### Risk Assessment

This is a positive outcome. Increased engagement suggests that users interacted more actively with the product and found value in the overall experience. Higher engagement often contributes to stronger retention and long-term customer value.

---

## Guardrail Metric 4: Average Days to Convert

| Metric                  |   Control | Treatment |     Change |
| ----------------------- | --------: | --------: | ---------: |
| Average Days to Convert | 8.86 days | 6.40 days | -2.46 days |

### Finding

Users in the Treatment group converted to paid subscriptions more quickly than users in the Control group.

### Risk Assessment

This is a favorable business outcome. A shorter conversion period enables the business to realize revenue sooner and indicates that the treatment helps users progress through the conversion journey more efficiently.

---

## Overall Guardrail Assessment

The guardrail analysis provides a comprehensive view of the treatment's impact beyond the primary conversion metric. The Treatment group demonstrated stronger engagement, faster conversion times, and maintained a relatively low Refund Rate. These results indicate that the treatment generated meaningful business benefits while preserving overall customer satisfaction.

The primary area of concern is the increase in Support Ticket Rate. Although this does not outweigh the positive impact of the treatment, it suggests that some aspects of the onboarding experience may require refinement. Additional monitoring and optimization of the onboarding process are recommended following rollout.

Overall, the Treatment group performed favorably across most guardrail metrics, and no critical issues were identified that would prevent the treatment from being considered for launch.





## Executive Summary

An A/B test was conducted to evaluate the effectiveness of a new treatment experience compared to the existing control experience. The objective was to determine whether the treatment could improve the North Star Metric, Paid Conversion Rate, while maintaining acceptable performance across key business and guardrail metrics.

The analysis found that the Treatment group significantly outperformed the Control group in Paid Conversion Rate. Statistical testing confirmed that the improvement was significant at the 5% significance level. Although some risks were identified, particularly an increase in support ticket volume, the overall business impact of the treatment was positive.

Based on the results of the experiment, the recommendation is to launch the treatment while continuing to monitor customer support and refund-related metrics.

---

## North Star Metric

### Paid Conversion Rate

Paid Conversion Rate was selected as the North Star Metric because it directly measures the percentage of users who become paying customers. Improving this metric has a direct impact on revenue growth and overall business performance.

Formula:

Paid Conversion Rate = Converted Users / Total Users

---

## KPI Tree Explanation

The KPI Tree was developed to identify the key business drivers influencing Paid Conversion Rate.

### Primary Driver 1: User Activation

Sub-Drivers:

* Trial Start Rate
* Onboarding Completion Rate

### Primary Driver 2: User Acquisition

Sub-Drivers:

* Traffic Source Quality
* Landing Page Visit Rate

### Primary Driver 3: Revenue Generation 

Sub-Drivers:

* Average revenue per user
* Subscription upgrade rate

### Guardrail Metrics

The following guardrail metrics were monitored to ensure that improvements in conversion did not negatively affect other business outcomes:

* Refund Rate
* Support Ticket Rate
* Days to Convert
* User Engaement

---

## Experiment Result Summary

The experiment compared user behavior between the Control and Treatment groups across several business metrics.

Key findings include:

* Higher Landing Page Visit Rate in the Treatment group.
* Higher Trial Start Rate in the Treatment group.
* Higher Onboarding Completion Rate in the Treatment group.
* Higher Paid Conversion Rate in the Treatment group.
* Improved user engagement.
* Faster conversion times.
* Slight increase in revenue per user.

The most important outcome was the increase in Paid Conversion Rate from approximately 3.17% in the Control group to approximately 6.99% in the Treatment group.

---

## Hypothesis Test Interpretation

A one-tailed two-sample t-test assuming unequal variances was conducted to determine whether the Treatment group achieved a significantly higher Paid Conversion Rate than the Control group.

### Test Inputs

* Control Group Size: 693 users
* Treatment Group Size: 715 users
* Significance Level (α): 0.05

### Test Results

* Control Conversion Rate: 3.17%
* Treatment Conversion Rate: 6.99%
* t Statistic: -3.2801
* One-Tail P-Value: 0.00053

### Decision Rule

Reject the null hypothesis if P-value < 0.05.

### Result

Since the p-value (0.00053) is less than 0.05, the null hypothesis was rejected.

### Business Interpretation

The Treatment group achieved a statistically significant improvement in Paid Conversion Rate compared to the Control group. This provides strong evidence that the treatment positively influences user conversion behavior.

---

## Guardrail Analysis

Several guardrail metrics were evaluated before making a final recommendation.

### Positive Findings

* Paid Conversion Rate improved significantly in the Treatment group.
* The treatment generated a higher number of paying users compared to the Control group.

### Risks Identified

* Refund Rate increased slightly in the Treatment group.
* Support Ticket Rate increased noticeably across multiple user segments.

Although the increase in support tickets represents a potential usability concern, the overall business impact remains positive because the improvement in conversion rate was statistically significant and substantial.

---

## Segment-Level Insights

Segment analysis was conducted using two user segments: Region and Device Type. Three metrics were evaluated across these segments: Paid Conversion Rate, Refund Rate, and Support Ticket Rate.

### Region Analysis

* The Treatment group achieved higher Paid Conversion Rates across most regions compared to the Control group.
* Refund Rates remained low across all regions, indicating limited customer dissatisfaction.
* Support Ticket Rates were generally higher in the Treatment group, suggesting that some users may require additional assistance after exposure to the treatment.

### Device Type Analysis

* Paid Conversion Rate improved across Desktop, Mobile, and Tablet users, with Mobile and Tablet users showing the strongest relative improvement.
* Refund Rates remained very low across all device categories.
* Support Ticket Rates increased across all device types in the Treatment group, with Desktop and Mobile users generating the highest support demand.

### Overall Segment Insight

The treatment delivered consistent conversion improvements across both Region and Device Type segments. While support ticket volume increased, no major segment-level decline in conversion performance was observed. This suggests that the treatment is broadly effective across different user groups, though additional user experience improvements may help reduce support requests after launch.

---


## Final Recommendation

### Recommendation: Launch with Monitoring

After reviewing the experiment results, hypothesis test findings, guardrail metrics, and segment-level analysis, the recommendation is to proceed with launching the new onboarding experience to all users.

The Treatment group delivered a meaningful and statistically significant improvement in the North Star Metric, Paid Conversion Rate, increasing from **3.17%** to **6.99%**. In addition, users in the Treatment group demonstrated stronger engagement, generated slightly higher revenue per user, and converted more quickly than users in the Control group.

Although the experiment identified an increase in the Support Ticket Rate, this risk does not outweigh the overall positive business impact observed. The Refund Rate remained low, and no major negative trends were identified across the analyzed user segments.

Based on the available evidence, the Treatment experience appears to be more effective at converting users into paying customers while maintaining acceptable performance across key business and guardrail metrics.

For these reasons, the Treatment should be launched, with continued monitoring of Support Ticket Rate and user feedback to ensure a smooth user experience after rollout.

---

## Risks and Limitations

 The experiment was conducted on a limited sample of users.
 Long-term customer retention was not measured.
 Increased support ticket volume may indicate onboarding or usability challenges.
 Results may vary as the treatment is exposed to a broader user population.
 Additional monitoring is recommended after rollout.

---

## Next Steps

1. Launch the treatment to all users.
2. Monitor Support Ticket Rate closely after deployment.
3. Track Refund Rate to ensure customer satisfaction remains stable.
4. Continue measuring Paid Conversion Rate after launch.
5. Conduct follow-up experiments focused on reducing support requests and improving onboarding efficiency.
6. Evaluate long-term retention and customer lifetime value in future analyses.


