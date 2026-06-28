# Part 2: KPI Framework, Business Experiment Analysis & Decision Recommendation

## Business Context

The company runs a subscription-based digital product. They launched a new onboarding and activation campaign to see if it would help more users convert to paid subscriptions. The main question was: should this new experience be rolled out to everyone, or stick with the existing onboarding?

Two groups were tested:
- Control group: existing onboarding (693 users)
- Treatment group: new campaign (715 users)

The experiment needed to show whether the new experience was actually better, while also checking that it didn't create other problems like more refunds or support issues.

---

## Dataset Description

The dataset contains 1,408 user records across two experiment groups. Each record includes:
- User signup and conversion information
- Device type and traffic source
- Onboarding completion status
- Revenue generated in first 30 days
- Support tickets and refund requests
- Engagement scores

Data was checked for missing values, duplicates, and outliers. Some columns had expected missing values (like days_to_convert which only applies to converted users). No records were removed during cleaning.

---

## North Star Metric

**Paid Conversion Rate** was selected as the main success metric.

This measures what percentage of users convert to paying customers. Since the company's business depends on subscriptions, improving this directly impacts revenue and growth. Other metrics like engagement and support tickets are important for context, but conversion rate is the primary goal.

---

## KPI Tree Summary

The KPI Tree was built around the North Star Metric (Paid Conversion Rate). It shows how user acquisition, activation, and revenue performance contribute to paid conversion. Guardrail metrics such as Refund Rate, Support Ticket Rate, and Engagement Score were also included to ensure that improvements in conversion did not negatively affect the user experience.


---

## Experiment Analysis Approach

The experiment compared Control vs Treatment across multiple metrics:

1. **Primary metric:** Paid Conversion Rate
2. **Supporting metrics:** Revenue per user, days to convert, engagement
3. **Guardrail metrics:** Refund rate, support tickets
4. **Segments:** Analyzed by region and device type

Data was checked for quality issues before analysis. All records were retained (no deletion) but flagged where needed.

---

## Hypothesis Test Summary

A two-sample t-test was used to compare conversion rates.

**Test Setup:**
- Null hypothesis: No difference between Control and Treatment
- Alternative hypothesis: Treatment has higher conversion
- Significance level: 0.05 (5%)

**Results:**
- Control conversion: 3.17%
- Treatment conversion: 6.99%
- p-value: 0.00053 (much less than 0.05)

**Conclusion:** The null hypothesis was rejected. Treatment had a statistically significant improvement in conversion.

---

## Guardrail Metrics Considered

Four guardrail metrics were reviewed to ensure the improvement didn't create problems:

| Metric | Control | Treatment | Assessment |
|--------|---------|-----------|------------|
| Refund Rate | 0.00% | 0.42% | Low risk - still very low |
| Support Ticket Rate | 9.24% | 16.08% | Moderate risk - users needed more help |
| Engagement Score | 57.03 | 62.93 | Positive - users more engaged |
| Days to Convert | 8.86 days | 6.40 days | Positive - faster conversion |

The increased support tickets are the main concern. Users found parts of the new onboarding confusing. But this doesn't outweigh the benefits.

---

## Final Recommendation

**Launch (with monitoring)**

The new onboarding should be launched to all users because:
- Conversion improved significantly (3.17% → 6.99%, statistically proven)
- Users are more engaged with the product
- Conversion happens faster
- Refund rate stayed low

The Support Ticket Rate increase (9.24% → 16.08%) means some users need more guidance. This should be fixed after launch with better documentation or tutorials, but it's not a reason to delay.

---

## Assumptions and Limitations

**Assumptions:**
- The test period was representative of normal user behavior
- The 1,408 users were randomly assigned to Control and Treatment
- Support ticket rate is a good indicator of onboarding difficulty
- Revenue data in first 30 days reflects actual subscription value

**Limitations:**
- We can't see how users perform over a longer period (retention, churn)
- The experiment was time-limited; patterns might change seasonally
- We don't know why support tickets increased (unclear instructions? Too many steps?)
- Some data was missing (days_to_convert only for converted users, engagement scores for 14 users)
- We have not removed the exact duplicates, hence there may be a slight variation in the values when compared to the data without the duplicates.


---

