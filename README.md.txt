
# Smart Discount Experimentation & Profitability Analysis  
### A Data-Driven Pricing Experiment in a Tech Gadget Marketplace

Discounts are one of the most commonly used growth levers in e-commerce.  
They promise higher conversions, increased engagement, and accelerated sales.

But do discounts actually improve business performance?

This project investigates that question by simulating a controlled **A/B pricing experiment** in a tech gadget marketplace.  
Rather than evaluating success through conversion metrics alone, the study examines the deeper economic consequences of discounting — including **revenue, profitability, and long-term customer value**.

The objective is simple yet strategically critical:

> **Can a discount strategy drive growth without eroding profit?**

Using Python, SQL, and statistical hypothesis testing, this analysis models customer behavior, measures treatment effects, and uncovers the trade-offs that define real-world pricing decisions.

## Business Context

Modern e-commerce platforms constantly experiment with pricing and promotions to influence customer behavior.  
Among these strategies, discounting remains one of the most powerful — and most misunderstood — tools.

While discounts can stimulate demand, they also introduce significant economic risk:

- Reduced per-order margins  
- Potential profit erosion  
- Cannibalization of full-price purchases  
- Long-term customer conditioning  

In high-volume marketplaces, even small pricing adjustments can produce outsized financial consequences.

---

## Problem Statement

This study simulates a pricing experiment within a **tech gadget marketplace** offering products such as smartphones, accessories, and consumer electronics.

The central business question:

> **Should the marketplace offer a 10% discount to improve performance?**

However, performance is defined beyond conversion metrics.

The analysis evaluates whether discounting:

✔ Increases conversion rates  
✔ Improves revenue per user  
✔ Enhances profitability  
✔ Creates segment-specific advantages  
✔ Preserves long-term customer value  

This framing reflects a realistic product and pricing decision faced by data science and growth teams.



## Experiment Design

To evaluate the impact of discounting, a controlled **A/B experiment** was simulated.

Users were randomly assigned to one of two groups:

| Group | Experience |
|-------|------------|
**Control (A)** | Standard pricing (no discount) |
**Treatment (B)** | 10% discount applied |

Randomization ensures that observed differences in performance can be attributed to the pricing intervention rather than underlying customer bias.

---

### Hypothesis

**Null Hypothesis (H₀):**  
Offering a discount does not change customer conversion behavior.

**Alternative Hypothesis (H₁):**  
Offering a discount increases conversion rates.

---

### Evaluation Framework

The experiment was assessed across multiple dimensions:

- **Conversion Rate** → Behavioral response  
- **Revenue per User (RPU)** → Top-line impact  
- **Profit per User (PPU)** → Unit economics  
- **Segment-Level Effects** → Heterogeneous responses  
- **Confidence Intervals & Significance Tests** → Statistical reliability  

This structure mirrors how real-world product, growth, and pricing experiments are evaluated in data-driven organizations.


## Customer Segmentation

Customer response to pricing strategies is rarely uniform.  
Different user cohorts exhibit distinct purchasing behaviors, price sensitivities, and lifetime value profiles.

To capture this realism, the simulation models four behavioral segments:

---

###  New Customers
Typically more price sensitive and promotion-responsive.  
Discounts may reduce acquisition friction but risk lowering early profitability.

---

###  Returning Customers
Demonstrate prior engagement and moderate loyalty.  
Expected to show smaller behavioral shifts under discount exposure.

---

###  High-Value Customers
Characterized by higher basket sizes and stronger purchase intent.  
Discounting may generate limited incremental conversions while compressing margins.

---

### Deal Seekers
Highly responsive to promotions and price reductions.  
Represent the segment most likely to exhibit strong treatment effects.

---

Segment-level analysis enables identification of **heterogeneous treatment effects**, a critical component of modern experimentation and personalization strategies.

## Metrics & Key Performance Indicators

To evaluate the effectiveness of the discount strategy, performance was measured using a combination of behavioral and financial metrics.

---

###  Conversion Rate
Measures the proportion of users completing a purchase.  
Primary indicator of customer response to discount exposure.

---

### Average Order Value (AOV)
Captures changes in basket size and purchasing intensity.  
Helps detect whether discounts drive incremental spend or merely reduce price realization.

---

###  Revenue per User (RPU)
Quantifies top-line performance at the user level.  
Balances conversion gains against potential discount-driven revenue dilution.

---

###  Profit per User (PPU)
Evaluates unit economics and margin sustainability.  
Critical for distinguishing growth that is financially accretive versus growth that erodes profitability.

---

###  Customer Lifetime Value (CLV Proxy)
Provides a simplified estimate of long-term value creation.  
Assesses whether short-term promotional gains translate into sustainable business impact.

---

Together, these KPIs provide a balanced view of **growth, monetization, and profitability**, reflecting how real-world experimentation outcomes are assessed.

## Results & Statistical Findings

---

###  Conversion Rate Impact

The discount strategy produced a measurable increase in customer conversions:

- **Control (A):** 10.33%  
- **Treatment (B):** 12.40%

**Effect Size**

- Absolute Lift → **+2.07 percentage points**  
- Relative Lift → **~20.1% improvement**

**Statistical Test**

A two-proportion Z-test was conducted to evaluate significance:

- Z-stat = −2.31  
- p-value = **0.0209**

Since p < 0.05, the conversion lift is **statistically significant** at the 95% confidence level.

**95% Confidence Interval**

+0.31pp → +3.83pp

This indicates a reliable positive treatment effect.

---

###  Revenue per User

Despite higher conversions, revenue per user declined slightly:

- **Control (A):** 9.83  
- **Treatment (B):** 9.54

- Absolute Change → −0.29  
- Relative Change → −2.93%

A Welch’s t-test indicated:

- p-value = **0.7748**

The revenue difference was **not statistically significant**.

**95% Confidence Interval**

−2.26 → +1.69

---

###  Profitability Impact

Profit per user showed a modest decline under discount exposure:

- **Control (A):** 2.95  
- **Treatment (B):** 2.86

This reflects margin compression effects commonly associated with promotional pricing.

## Segment-Level Insights

Aggregate metrics often mask critical behavioral differences across customer cohorts.  
Segment-level analysis revealed substantial variation in discount effectiveness.

---

###  Deal Seekers

Discount exposure generated a strong positive response:

✔ Conversion rate increased significantly  
✔ Revenue per user improved  
✔ Profitability increased  

This segment demonstrated high price sensitivity, making promotions economically effective.

---

###  High-Value Customers

Results indicated a profitability risk:

- Minor conversion lift  
- Revenue per user declined  
- Profit per user decreased materially  

This suggests **margin erosion and potential cannibalization**, where discounts reduce profit from customers likely to purchase at full price.

---

###  New Customers

Observed outcomes were mixed:

✔ Moderate conversion improvement  
⚠ Slight decline in profitability  

Discounting reduced acquisition friction but compressed early margins.

---

###  Returning Customers

Minimal behavioral change detected:

- Small conversion variation  
- Negligible revenue/profit impact  

Indicates limited pricing sensitivity.

---

These findings highlight the presence of **heterogeneous treatment effects**, emphasizing that discount strategies should be evaluated at the segment level rather than relying solely on aggregate performance.


## Profitability Simulation & Scenario Analysis

To evaluate the economic sensitivity of promotional strategies, a scenario analysis was conducted across multiple discount depths.

| Discount Level | Avg Revenue per User | Avg Profit per User |
|----------------|----------------------|----------------------|
5%  | 9.70 | 2.91 |
10% | 9.19 | 2.76 |
15% | 8.68 | 2.60 |
20% | 8.17 | 2.45 |

---

###  Key Observation

Increasing discount levels produced a **steady decline in both revenue and profitability per user**.

While deeper discounts may stimulate demand, the simulation demonstrates that excessive promotional intensity significantly erodes unit economics.

---

###  Strategic Implication

Discount strategies must balance:

✔ Conversion lift  
✔ Revenue preservation  
✔ Margin sustainability  

This analysis reinforces that higher engagement does not guarantee higher profitability, particularly in margin-sensitive retail environments.

## Customer Lifetime Value (CLV Proxy)

Short-term experimental gains do not always translate into sustainable business value.  
To approximate long-term impact, a simplified CLV proxy model was constructed using profit and retention assumptions.

| Group | Avg CLV Proxy |
|-------|----------------|
Control (A) | **17.10** |
Discount (B) | 16.60 |

---

###  Key Insight

Although discounting improved conversions, the **CLV proxy declined slightly** for the treatment group.

This suggests that margin compression effects from discounted transactions may outweigh the incremental value generated by increased purchases.

---

### Strategic Interpretation

Promotional strategies that drive short-term behavioral lift may still reduce long-term value if:

- Per-order profitability declines  
- High-value customers are discounted unnecessarily  
- Customer expectations shift toward discount dependency  

Evaluating experimentation outcomes through a lifetime value lens is critical for sustainable decision-making.

## Conclusion & Business Recommendation

This study evaluated the impact of a 10% discount strategy using a simulated A/B pricing experiment.

Key findings:

✔ Conversion rates increased significantly  
✔ Revenue per user did not improve meaningfully  
✔ Profitability declined slightly at the aggregate level  
✔ Strong variation observed across customer segments  
✔ Long-term value (CLV proxy) decreased modestly  

---

###core Insight

> **Statistically significant improvements in conversion metrics did not translate into improved business performance.**

Discounting stimulated customer behavior but introduced margin compression effects that reduced profitability.

---

## Business Recommendation

Adopt a **targeted discount allocation strategy** rather than blanket discounting.

Offer discounts to:

✔ Deal Seekers  
✔ Highly price-sensitive customers  

Avoid discounting:

✖ High-Value Customers  

---

### Future Exploration

Potential next experiments:

- Personalized discount depth  
- Behavioral trigger-based promotions  
- First-purchase incentives  
- Segment-specific pricing strategies  

A balanced experimentation framework should optimize both **customer engagement and unit economics**.

## Experimentation Risks & Limitations

While the simulation provides structured insights into discount effectiveness, real-world experiments introduce additional complexities:

---

Selection Bias
If treatment exposure is not fully randomized, observed effects may reflect underlying customer differences rather than causal impact.

---

 Novelty Effects
Users may temporarily respond to discounts due to short-term excitement rather than sustainable behavioral change.

---

 Cannibalization
Discounts may convert users who would have purchased at full price, reducing incremental profitability.

---

Margin Compression
Higher conversion rates may mask declining per-order economics.

---

Long-Term Behavioral Shifts
Frequent discounting can condition customers to delay purchases or become promotion-dependent.

---

Recognizing these risks is critical when interpreting experimental outcomes and designing scalable pricing strategies.
