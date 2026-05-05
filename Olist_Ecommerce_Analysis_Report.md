# Olist Brazil E-Commerce Operations Analysis & Logistics Strategy Optimization

> **Dataset**: Olist Brazilian E-Commerce Public Dataset (~100K orders, 2017–August 2018)
> **Author**: Cristina Yang | **Tools**: SQL · Tableau · Python
> **GitHub**: [Olist-eCommerce-Growth-Analysis](https://github.com/yancristina071/Olist-eCommerce-Growth-Analysis)

---

## 1. Executive Summary

This project analyzes approximately 100,000 real orders from the Brazilian e-commerce platform Olist (August 2017–2018) across five dimensions: overall business performance, regional distribution, category structure, logistics fulfillment, and user behavior. The goal is to identify core bottlenecks constraining platform growth quality and propose actionable logistics optimization strategies.

| Metric | Value |
|---|---|
| YoY GMV Growth (Jan–Aug 2018) | **+137.6%** |
| Average Freight-to-Price Ratio (2018) | **17%** ↑ vs. 2017 |
| Logistics-related Negative Reviews (2018) | **50.1%** ↑ vs. 2017 |
| Repeat Purchase Rate (2018) | **3.4%** ↓ vs. 2017 |

### Core Findings & Recommendations

| Dimension | Key Finding | Critical Issue | Priority Action |
|---|---|---|---|
| Business Overview | GMV doubled but repeat rate dropped from 5.04% to 3.41%; growth relies on new user acquisition | Platform in "buy-traffic" phase; VIP retention < 1% | Elevate repeat rate to co-KPI alongside GMV |
| Regional | Top 3 provinces contribute 63.5% GMV; remote provinces have freight-to-price > 30% | RR province fulfillment rate only 90.1%; freight 2.3× SP | Implement geo-tier differentiated SLA management |
| Category | Home + Electronics + Gifts contribute ~50% GMV | Home Appliances has highest logistics cost and spike in negative reviews | Prioritize Home Appliances for forward warehouse pilot |
| Logistics | Non-fulfillment rate spikes to 21.8% when freight ratio > 50% (10× platform average) | Heavy reliance on Brazil Post; March 2018 strike caused review spike | Implement 3-tier SLA incentive/penalty mechanism for sellers |
| User Behavior | Long-installment users' LTV is 3.3× platform average | Lost VIP overdue rate 1.6× retained group, proving logistics is top churn driver | Proactively reach top-20% (by M value) lost VIPs with SLA compensation vouchers |

---

## 2. Research Questions Summary

| Research Question | Key Conclusion | Key Metric | Chapter |
|---|---|---|---|
| Overall GMV trend | Triple-digit growth; Nov 2017 Black Friday was the inflection point; AOV stable at 161 BRL; growth driven purely by volume | YoY +137.6%; AOV 161 BRL | Ch. 4 |
| Regional sales performance | SP province holds 37.3% but lowest net AOV (124.8 BRL) — lowest freight cost unlocks high-frequency purchasing; PB has highest AOV; RO has highest payment premium; RR has lowest fulfillment rate | SP GMV 37.4%; PB AOV 264.1 BRL; RR fulfillment 90.9% | Ch. 5 |
| Category performance | Home (22.8%), Electronics (13.9%), Gifts (12.9%) form a three-pillar structure; Gifts have strong seasonal pulses; Home Appliances has highest AOV (276 BRL) but highest logistics cost | Three pillars ≈ 50% revenue | Ch. 6 |
| Logistics impact on UX | Delivery is highly correlated with reviews: 50% of negative reviews cite logistics; 40% of positive reviews mention delivery | 51.1% of negative reviews linked to logistics | Ch. 6 |
| Freight ratio vs. fulfillment | 0–25% freight ratio = healthy zone; > 50% → non-fulfillment rate 10× average | Non-fulfillment in "failure zone": 21.8%; negative review rate: 62.5% | Ch. 6 |
| Payment & installments | Credit card accounts for 74.7%; long-installment users (13–24 periods) have LTV 3.3× average; installments are prerequisite for high-AOV orders | LTV leverage 3.3× | Ch. 7 |

---

## 3. Background & Methodology

### 3.1 Brazilian E-Commerce Market Context (2017–2018)

| Dimension | Market Data | Relevance to This Project |
|---|---|---|
| Market Scale | H1 2018 e-commerce revenue: 23.6B BRL (+12.1% YoY); 54.4M orders (+8% YoY) | Validates Olist's 2018 +139.4% GMV growth — far exceeding industry; confirms high-growth phase |
| Logistics Speed | Typical delivery: 5–15 business days (Correios as main carrier); longer in remote areas; 44%+ consumers abandoned purchases due to long delivery | Directly supports core thesis: logistics is Brazil's biggest e-commerce bottleneck. Olist dataset shows AM province avg 44.67 days; RR fulfillment only 89.1% |
| Payment Structure | Credit card 60–70%; Boleto (bank slip) 20–30% | Olist data: credit card 74.68%, Boleto 19.9% — consistent with industry, validates data representativeness |
| Competitive Environment | Chinese cross-border platforms (e.g., AliExpress) attract 46% of cross-border consumers | Highlights urgency of reducing freight-to-price ratio |

> ⚠️ **Calibration Note**: Industry reports citing "41.5% repeat buyer share" use a different definition (historical buyers' orders / total orders) than this project's customer_unique_id-based repeat rate (~3–5%). These figures are NOT comparable.

### 3.2 Olist Platform Overview

Olist (founded 2015) is a Brazilian SaaS e-commerce services platform connecting SME sellers to major marketplaces. It does not hold inventory or manage logistics directly. Core services:

- **Software**: Multi-channel unified management tools for sellers
- **Channel Access**: Integration with major platforms (MercadoLivre, Americanas, etc.)
- **Reputation Sharing**: Platform-level rating system lowers cold-start barriers for sellers

**Analytical implications**:
- All logistics optimization recommendations in this report are implemented indirectly via **seller incentive/constraint mechanisms** and **traffic allocation algorithms**, not direct logistics control.
- Review data may be systematically biased: Olist surveys trigger at delivery or estimated arrival (whichever is earlier), meaning some scores are captured before actual delivery.

### 3.3 Dataset Description

- **Source**: Olist Brazilian E-Commerce Public Dataset
- **Scope**: ~100K orders, 2016–August 26, 2018
- **Analysis Window**: January 2017–August 26, 2018 (2016 excluded due to minimal data)
- Data has been anonymized by Olist; sellers and customers are not identifiable.

### 3.4 Data Processing & Tools

#### 3.4.1 Data Cleaning
- Joined orders, products, payments, and reviews tables via order_id
- Removed records with missing review content
- Standardized text (lowercased, stripped punctuation)
- Extracted keywords and classified review topics (logistics, product, service, etc.)

#### 3.4.2 Data Modeling

Three core tables were constructed in SQL:

| Table | Grain | Use |
|---|---|---|
| **Product-Level Table** | One row per item per order | Category performance, pricing structure |
| **Order-Level Table** | One row per order | Order value, logistics speed, payment method, geo-location |
| **Customer Review Table** | One row per order | Review score, review classification |

Tables were joined in Tableau via Relationships for cross-granularity dashboard analysis.

#### 3.4.3 Tools
- **SQL**: Data cleaning and modeling
- **Tableau**: Data visualization and dashboard design

### 3.5 Metric Definitions

| Metric | Definition |
|---|---|
| **Fulfilled** | Order status = 'delivered' |
| **Valid Order** | Fulfilled OR (not fulfilled AND estimated delivery + 15 days ≤ 2018-08-26) |
| **AOV** | `SUM(payment_value) / COUNTD(order_id)` |
| **Net AOV** | `SUM(product_price) / order_count` (excludes freight) |
| **Payment Premium Rate** | `(payment_value − product_price) / product_price` |
| **Customer LTV (simplified)** | `AVG({FIXED [customer_unique_id] : SUM(payment_value)})` |
| **Freight Ratio (aggregate)** | `SUM(freight) / SUM(product_price)` — used for provincial/category comparisons |
| **Freight Ratio (row-level)** | Per-order freight / product price — used for distribution analysis |
| **Order Churn Amount** | Total GMV of all cancelled orders |
| **Recovery Potential** | Simulated GMV recoverable after optimization (based on industry elasticity assumptions) |
| **Delivery Distance** | `DISTANCE([seller_location], [customer_location], 'km')` |
| **Long-Distance Order** | > 1,500 km = "structural imbalance" |
| **RFM Model** | R: days since last order; F: order count; M: total payment amount |

> ⚠️ All ROI simulations (conversion elasticity 1.5%, time-to-speed recovery 3.0%) are based on industry benchmarks and should be validated via A/B testing.

---

## 4. Business Overview: The Retention Crisis Behind Explosive Growth

### 4.1 Performance: Triple-Digit Growth, Stable Operations

**4.1.1 Annual Dashboard**

- **Scale vs. efficiency mismatch**: Jan–Aug 2018 revenue +137.6% YoY; SKU count +106.2%; active sellers +93.2%; customers +134.1%. Yet AOV remained flat at ~161 BRL. Growth is entirely driven by new user volume, not higher order values or repeat purchases.
- **Retention crisis signal**: Repeat purchase rate dropped from 5% to 3.4%, at historical lows. Logistics negative review rate rose 4.7 percentage points in parallel — highly correlated (causal attribution: see Ch. 7).

> Note: 2018 Q4 data is unavailable. Analysis uses 2017 and Jan–Aug 2018 windows for consistency. AOV includes installment interest in payment value — slightly above pure product transaction value, but does not affect trend conclusions.

### 4.2 Annual Trend: November 2017 Black Friday Was the Inflection Point

- GMV surged from ~120K (Jan 2017) to 1.01M (Nov 2017) — **+742%** — and never returned to pre-November levels.
- **Core finding**: This was a pure order-volume explosion, not a category upgrade. Nov 2017 AOV stayed at 150–170 BRL, in line with the full-year average.
- **November 2017 new customers contributed 98.5% of GMV**, but next-month retention was only **0.55%** — confirming Black Friday was a pure acquisition event, not a loyalty-building one.
- **Business implication**: Black Friday was a "scale inflection point," not a "quality inflection point." The platform needs to define "growth quality" targets to avoid continuing to buy low-quality orders at high acquisition cost.

---

## 5. Regional Performance: A Supply-Constrained Buying Landscape

### 5.1 High Geographic Concentration: Top 3 Provinces = 63.5% of GMV

| Province | GMV Share | Fulfillment Rate | Net AOV (BRL) | Payment Premium | Freight Ratio |
|---|---|---|---|---|---|
| SP (São Paulo) | **37.3%** | 97% | 124.6 | 15.2% | 13.8% |
| RJ (Rio de Janeiro) | ~13% | ~96% | 141.9 | 17.5% | 16.8% |
| MG (Minas Gerais) | ~11.7% | ~95% | 136.3 | 18% | 17.1% |
| PB (Paraíba) | Low | — | 215.4 | 22.8% | — |
| RO (Rondônia) | Low | — | High | **31.9%** | 24.7% |
| RR (Roraima) | Low | **90.9%** | — | 27.8% | ~48 BRL |

**Key observations**:
- **SP's "AOV depression"**: SP has the lowest net AOV (124.6 BRL) — not thin-margin selling, but a result of the province's role as logistics hub. Lower freight unlocks high-frequency, lower-value orders. Elsewhere, high freight filters out low-price orders, artificially inflating AOV.
- **Remote area premium trap**: RO province customers pay a 31.9% payment premium — highest in the platform. Scarcity of delivery options overrides price sensitivity.
- **Fulfillment risk (RR province)**: 90.9% fulfillment rate (platform's lowest). Combined with 27.8% payment premium: users pay more and receive less reliably. A major brand reputation risk.

### 5.2 SP's AOV "Depression" — The Cost Advantage Logic

SP's freight ratio (13.8%) is 4.5 percentage points below non-SP provinces (18.3%). This acts as an "invisible wall" blocking conversion of lower-value orders in other provinces. The freight gap functions as a **geographic filter**: outside SP, only higher-value orders survive, which mechanically raises AOV.

### 5.3 Spatial Resource Mismatch: Brazil's "South Supplies North" Problem

- **Supply side**: 80%+ of seller supply concentrated in SP and southern provinces.
- **Demand side**: Northern provinces have real demand, but no local supply — orders travel 2,000+ km on average (equivalent to London → Tehran).
- **AM (Amazonas) province**: Average delivery time **44.67 days** — 4.9× SP's 9.08 days.
- Infrastructure constraints (e.g., highway BR-319 frequently impassable) make northern logistics costs multiples of southern costs.
- **Fragility risk**: Long-chain supply is highly vulnerable to weather, strikes (e.g., March 2018 postal strike), and other disruptions.

**Management recommendations**:
1. Show honest tier-based estimated delivery times on the order page (not a single national estimate).
2. In remote provinces, prioritize displaying high-value-density products (electronics, beauty) to offset high freight costs via SKU optimization.

---

## 6. Category Structure: Three Pillars and Seasonal Opportunities

### 6.1 Three-Pillar Category Landscape

| Category | GMV Rank | AOV (BRL) | Notes |
|---|---|---|---|
| Home & Furniture | 1st | 148 | High-frequency low-price; "flywheel" category; median weight 2.3kg |
| Electronics & Tech | 2nd | ~180 | Strong Q3/Q4 seasonality |
| Party & Gifts | 3rd | 217.9 | Seasonal pulse; high premium |
| Home Appliances | — | **276** | Highest AOV; highest logistics cost + highest negative review rate |
| Beauty & Health | Stable | ~120 | Anti-cyclical; steadiest cash flow |
| Food & Drinks | Low | 89.1 | Lowest AOV; best as traffic entry/bundle driver |

### 6.2 Category Sales Trends

**Four commercial insights**:

1. **Home & Furniture is the "anchor"**: Consistently the top category year-round (20–25% share), low volatility. Use as baseline volume for freight rate negotiations.
2. **Electronics' "Q3 pre-emption effect"**: Significant expansion from August, peaking in September–October. Pre-season back-to-school demand splits consumer budgets before Black Friday.
3. **Party & Gifts' "pulse explosion"**: Share roughly doubles in H2 (Nov–Dec). Both a GMV peak and a logistics stress test. Missing the delivery window = total order loss.
4. **Beauty & Health's "anti-cyclical resilience"**: Stable share with slight year-end uptick. Staple category, least seasonal — platform's steadiest cash flow.

**Recommendations**:
- **Supply chain forward planning**: Electronics buying and marketing should start in early August, not wait for November.
- **Logistics prioritization**: In November–December, prioritize Gifts delivery commitments — these orders expire after Christmas.

#### 6.2.1 Electronics Sub-Category Drill-Down (2017)

- **Computer Accessories & Telephony**: Black Friday peak confirming both as top promotional drivers.
- **Computers**: Unusual spike in September (0 → ~55K), then again in November. The September "surge from nowhere" likely reflects a major supply event (new supplier onboarding, bulk purchase, back-to-school new product launch), not organic seasonality.
- **Consoles, Audio, Telephony**: Relatively flat all year (< 15K).

#### 6.2.2 Party & Gifts Sub-Category Drill-Down (2017)

- **Watches & Gifts**: GMV surged from < 10K (January) to 105K (November) — 10× growth. Black Friday + Christmas gift effect.
- **Cool Stuff**: Premium tech gadgets with identical seasonality to watches — two sub-categories form the core of Olist's gifts market.
- **Christmas/Party Supplies**: Near-zero before October, peaks in November. Supply chain must complete inventory intake by September.
- **December pullback**: Operational focus should shift from "promotion" to "guaranteed delivery before Christmas."

### 6.3 Breaking the "High Freight, Slow Delivery, High Churn" Cycle: Category-Tiered Fulfillment

#### Logistics Performance by Category

- **Home Appliances** sits in the "dual-high" zone (highest freight + slowest delivery) AND shows the steepest repeat-rate drop as delivery time increases. This is the platform's highest-risk failure point. High freight does not convert to better speed — destroying repeat confidence for high-value customers. **Recommend as priority for forward warehouse pilot over Home & Furniture.**
- **Home & Furniture** shows defensive stability — moderate freight, low volatility. Best as negotiation baseline for carrier rates.
- **Fashion & Accessories and Food & Drinks** show a counterintuitive pattern: repeat rates remain stable or even higher with longer delivery times in remote areas.

#### Drill-Down: High-Retention Remote Categories

| Category | Pattern | Interpretation | Implication |
|---|---|---|---|
| Food & Drinks | Repeat rate 10.2% in 13+ day delivery zone; rating 3.932 | "Patient users" — staple need, limited alternatives | Use as remote-area anchor SKU |
| Fashion & Accessories | Repeat rate stable (7.4%) but rating drops (4.045 → 3.621) | Constrained choice, not satisfaction — latent churn risk | Forward warehouse opportunity |

**Business recommendations**:
- **SKU focus**: Identify long-distance-insensitive SKUs (long shelf life, non-fragile, low volume/weight) as primary remote area conversion drivers.
- **Profit substitution**: Let high freight naturally filter high-net-worth customers; redirect resources from "freight subsidies" to "precision marketing."

---

## 7. Logistics Fulfillment Deep Dive

### 7.1 Freight Friction: Four Tiers of Experience Divergence

| Tier | Freight Range | Fulfillment Rate | Avg Delivery (days) | Avg Freight (BRL) | Repeat Rate |
|---|---|---|---|---|---|
| Core (e.g., SP) | Low | ~97% | 8–9 | ~15 | 3.26% |
| Mid-tier | Medium | ~94% | 10–12 | ~25 | ~2.8% |
| Remote (e.g., AM) | High | ~92% | 30–44 | ~40 | ~2.5% |
| Extreme (e.g., RR) | Highest | **~89%** | **~30** | **~48** | 2.33% |

**Key findings**:
- Core areas (SP): Even negatively-reviewed orders average only 8.18 days — below the platform average for positive reviews (11.26 days). Speed is the baseline expectation.
- Remote areas (RR, AM): "Triple penalty" — high freight + long delivery + low fulfillment rate. Users pay more for worse service.
- Fulfillment efficiency positively correlates with retention: High-efficiency (SP) → low freight + high fulfillment → stable repeat purchasing (3.26%). Low-efficiency (RR) → high freight + unreliable fulfillment → constrained repeat (2.33%).

### 7.2 Freight Ratio's Deep Impact on Fulfillment

| Zone | Freight Ratio | Non-Fulfillment Rate | Avg Delivery (days) | Negative Review Rate |
|---|---|---|---|---|
| Healthy (0–25%) | Low | **~2.2%** | 8–9 | Low |
| Resistance (25–50%) | Medium | ~5–10% | 10–13 | ~42% |
| Failure (> 100%) | "Freight > Product" | **21.8%** (10× avg) | 12.1 | **62.5%** |

**"Failure Zone" user profile**:
- Lowest AOV; mostly installment payment; churn rate 26.9%.
- **Conclusion**: Not because products are heavy (weight only 1.3–1.7 kg). Low-price products entered long-haul, inefficient logistics chains — customers abandoned or gave 1-star reviews during lengthy waits.

### 7.3 Seller Outbound Lead Time & UX Analysis

**Key data**:
- 86% of orders are picked up within 6 days; 75% within 4.1 days.
- 5-star orders: IQR tightly bounded, upper whisker capped at **7 days**.
- 1-star orders: widely distributed, concentrated after 10 days.

> **Management insight**: 7 days is the psychological threshold. The goal isn't to "go fast" — it's to **"prevent slow."** Blocking extreme delays beyond 7 days cuts off the primary source of negative reviews.

**Category-specific delay sensitivity**:

| Category | Sensitivity | Action |
|---|---|---|
| Baby & Kids, Home Appliances | HIGH — negative review rate > 70% after 15 days | Strict entry standards + heavy compensation |
| Home & Furniture, Books | LOW — users tolerant up to 14 days | Can relax penalty threshold to 10 days |

### 7.4 Seller Fulfillment SLA Framework

| Stage | Outbound Standard | Incentive/Penalty | Coverage |
|---|---|---|---|
| 🟢 Green (Fast Track) | ≤ 4 days | +10–15% search exposure weight; "Fast Shipping" badge; 3-star reviews from fast delivery excluded from store rating | ~75% of orders |
| 🟡 Yellow (Buffer) | 5–7 days | "Packing in progress" push notifications; daily backend reminders; no reward or penalty | ~10–15% |
| 🔴 Red (Penalty) | > 7 days (furniture/custom > 10 days) | Auto-deduct 5–10% deposit as cash voucher to customer; search demotion until 30-day speed recovery | ~5–10% |
| ⛔ Shutdown | > 14 days unreported | Forced order cancellation; seller blacklisted | < 5% |

> ⚠️ Category differentiated penalty thresholds: Baby & Kids and Home Appliances → stricter entry and compensation standards. Home & Furniture → can extend tolerance to 10 days.

### 7.5 Business Recommendations

1. **Differentiated fulfillment by region**:
   - Core areas (SP): Partner with premium carriers; target delivery ≤ 5 days; optimize lightweight freight pricing.
   - Remote areas: Display honest tier-based delivery estimates on order page; establish overdue compensation mechanism.

2. **Freight-AOV linkage mechanism**:
   - Raise free shipping thresholds (e.g., 300 BRL); guide users to "add more for free shipping" to increase AOV and spread unit logistics cost.

3. **Product mix optimization for remote areas**:
   - Restrict low-value or heavy products; prioritize high-value-density products; set minimum order thresholds.

4. **Supply chain forward positioning (medium-term)**:
   - Partner with 3PLs; incentivize sellers to pre-stock closer to demand centers using traffic advantages.
   - For high-AOV orders, use SLA scoring to guide sellers toward faster channels (commercial express, air freight) via traffic weighting.

---

## 8. Supply Chain Optimization: ROI Simulation

### 8.1 MG Province Logistics Optimization

MG (Minas Gerais) is Olist's 3rd-largest GMV province (11.7%) but faces significant supply chain pressure: freight ratio 18.1% (vs. SP's 15.3%), average delivery 8.7 days — borderline "resistance zone."

**Simulation: SP-benchmarked optimization**

| Optimization Direction | Current (MG) | Target (SP baseline) | Improvement |
|---|---|---|---|
| Freight Ratio | 17.1% | 13.8% | -3 percentage points |
| Avg Delivery Time | 8.7 days | 5.5 days | -3 days |
| Target Order Pool | — | Orders with freight ratio 25–35% (~3,551 orders) | Most price-sensitive abandoned carts |

**Order distribution by freight ratio bucket (MG province)**:

| Bucket | Order Count | Share |
|---|---|---|
| 0–10% (minimal sensitivity) | 1,451 | 12.5% |
| 10–25% (healthy zone) | 4,262 | 36.8% |
| 25–50% (resistance zone) | 3,410 | 29.4% |
| 50–100% (danger zone) | 1,837 | 15.9% |
| > 100% (failure zone) | 775 | 6.7% |

> Observation: Order density in the 10–25% bucket is 2.1× that in the 25–50% bucket — directionally consistent with "high freight suppresses conversion." Density difference may also reflect product mix and distance effects. The 1.5% elasticity coefficient used in this simulation is an industry assumption; recommend A/B testing for validation.

**ROI Results**:

| Item | Amount (BRL) | Note |
|---|---|---|
| MG Province 20-month GMV Loss | -37,300 | Jan 2017–Aug 2018 |
| Freight Optimization Recovery (0.5% / 1.5% / 3% elasticity) | +2,855 / +8,570 / +17,130 | 3,551 orders × AOV × elasticity |
| Speed Recovery | +17,140 | 3,551 orders × AOV × 3.0% |
| **Total Recoverable GMV** | **+19,995 / +25,710 / +34,270** | **Recovers 53.6%–91.8% of losses** |
| Annualized loss (current) | -22,380/yr | |
| Annualized incremental value after optimization | **+11,900–20,600/yr** | |

**Recommended SKUs for MG Forward Warehouse**:

| Prioritize | Reason | Defer | Reason |
|---|---|---|---|
| Home & Furniture (< 3kg) | High turnover; low freight | Large Furniture | High volume; high inventory cost |
| Beauty & Health | Staple; fast turnover; durable | Home Appliances | High SKU price; capital pressure |
| Books & Stationery | Lightweight; high frequency; standardized | Food & Drinks | Complex shelf-life management |
| Electronics Accessories | High value density; durable | Party & Gifts (seasonal) | High seasonal variance; high dead stock risk |

**Action recommendations**:
1. **Freight subsidy experiment**: Start with a ~2,000 BRL MG freight subsidy test to validate whether conversion elasticity falls within the 0.5%–3% assumption range.
2. **Carrier route optimization**: Evaluate whether faster/cheaper alternatives to Correios exist to recover 53.6%–91.8% of losses.
3. **SLA reward mechanism**: Reward high-speed, low-negative-review MG sellers with traffic boosts; use existing data to identify quality logistics partners without direct chain control.

---

## 9. User Behavior Analysis

### 9.1 Temporal & Spatial Ordering Patterns

**Time-of-day pattern**:
- Orders surge from 7 AM; first peak at **10:00 AM**; sustained high volume until 9–10 PM.
- Reflects Brazil's e-commerce buyers primarily ordering during work hours and evening.

**Day-of-week pattern**:
- Concentrated Monday–Friday; Monday peak (~16K orders), Saturday trough (~11K).
- B2B logistics "rest rhythm" constrains consumer impulse purchasing.
- Service pressure comes from **Monday order pile-up** (instant pick-pack surge), not intraday hour variation.

**Recommendations**:
1. **Marketing focus**: Concentrate promotions and push notifications at 10:00 AM and 4:00 PM — peak conversion windows.
2. **Elastic staffing**: Alert sellers to Monday peak in advance; pre-prepare inventory and packaging.

### 9.2 RFM User Segmentation

| Segment | Criteria | Core Characteristics | Strategy |
|---|---|---|---|
| **Champion Users** | R > 3 AND F > 3 | Recent + frequent buyers; core profit source | Priority logistics protection; exclusive SLA insurance |
| **Promising Users** | R > 3 AND F < 3 | Recent new buyers; high conversion potential | Push related products; 7-day post-purchase follow-up |
| **At-Risk VIPs** | R < 3 AND F > 3 | Past frequent buyers; long dormant; competitor poaching risk | No-threshold recovery vouchers; prioritize top-20% M-value |
| **Hibernating Users** | R < 3 AND F < 3 | Low frequency + long dormant; low value or fully churned | Low-cost maintenance; no high-frequency outreach |

### 9.3 VIP Churn Attribution: High Correlation with Logistics

#### 9.3.1 Long-Cycle User Health Scan (Jan–Aug 2018)

- **VIP asset near-zero**: 16,772 core value users in January → retention rate < 1% by August. The majority downgraded or churned. Platform lacks mechanisms to drive repeat purchases within 6–7 months from high-value users.
- **Fake structural prosperity**: While 20K "new value users" surface in May, the mass downgrade of core old users means the platform is losing its high-LTV foundation.

**RFM dual-period analysis (T1 = March 2018, T2 = May 2018)**:

- **Inventory collapse**: Of "Champion Users" in March, only **35.6% remained**; 64.4% (12,591 users) downgraded to "At-Risk" status.
- **Lost VIP vs. Retained VIP logistics experience comparison (March)**:
  - Lost VIP avg delivery: **10.96 days**; overdue rate: **21.1%** (vs. retained group's 13.0%) — **1.6× higher**.
  - Lost VIPs had previously spent **2.018M BRL** on the platform.
  - Despite similar average review scores (3.59 vs. 3.68), the significant overdue rate gap proves logistics damage to old users shows as **"silent withdrawal" not public complaints**.

> **2018 Q1 context**: A visible logistics fulfillment spike appeared in Q1, coinciding with the March 2018 Brazil Post strike.

**Conclusions**:
- **Logistics is the primary churn driver**: Data strongly suggests logistics delays are highly correlated with VIP churn. Recommend A/B testing to validate causality.
- **Monitoring metric revision**: Introduce "latent overdue rate" as a leading indicator for retention monitoring.
- **Precision recovery strategy**: Proactively reach the top 20% by M-value of the lost group ("big spenders") — proactive customer service outreach or high-value no-threshold SLA compensation vouchers.

#### 9.3.2 User Profile & Category Preference by RFM Segment

- SP province dominates all user segments (> 45%) — geographic proximity has NOT translated to user loyalty.
- 45%+ of all traffic is captured by "Hibernating Users"; Champion User penetration < 3% across most categories.
- Current platform purchasing pattern: low frequency, lightweight, single category — primarily around 2.3kg home goods. Platform brand trust has not extended across categories for high-net-worth users.

### 9.4 Payment Preferences

- **Credit card**: 74.68% (dominant; reflects Brazil's high dependence on credit installments)
- **Boleto (bank slip)**: 19.9% (key channel for non-credit-card users)

#### 9.4.1 Installment Payments: LTV Multiplier

| Payment Type | LTV Multiple | Notes |
|---|---|---|
| Full payment | 0.93× avg | Below platform average |
| Short installments (1–6 periods) | ~1× | Near average |
| Medium installments (7–12 periods) | ~1.5× | Above average |
| Long installments (13–24 periods) | **3.3×** | Premium segment anchor |

**Key findings**:
- **Installments are the AOV unlock**: Platform AOV only 137 BRL, but long-installment customers' LTV reaches ~450 BRL — installments raise payment ceiling by **230%+**.
- **"Threshold effect"**: Full payment users spend even less than average — without installment options, most users can only afford basic low-cost products.
- In Brazil's high-inflation, low-savings environment, installment payment is not optional — it's the **prerequisite for converting high-AOV categories** (appliances, computers).

---

## 10. Review System Analysis

### 10.1 Rating Distribution & Logistics' Central Role

| Category | Share |
|---|---|
| Not rated | 58.94% |
| Positive (4–5 stars) | 26.59% |
| Negative (1–2 stars) | 10.93% |
| Neutral (3 stars) | 3.57% |

**Key findings**:
- Among negative reviews, **50.15%** cite logistics issues.
- Among positive reviews, **39.81%** credit delivery performance — exceeding product satisfaction (20.77%).
- **Logistics is the experience**: Delivery variation influences ratings more than product quality itself.
- **Silent risk**: 58.94% of "not rated" orders are the platform's silent asset. During logistics disruptions (e.g., March 2018 strike), this silent group converts to churn, not just complaints.
- **Optimization priority**: Every 1% improvement in logistics abnormalities contributes more to brand repair than equivalent improvements in pricing or customer service.

### 10.2 External Events Impact on Service Quality

- **Black Friday 2017 (November)**: Negative review proportion rose — logistics and service bottlenecks during traffic peaks.
- **March 2018 Brazil Post Strike**: "Delivery" and "service/website" complaint share both spiked above 55% — far above "product" issues. Platform's over-reliance on a single carrier (Correios) caused a delivery collapse; negative reviews hit their peak that month.
- Product quality negative review share (green line) remained relatively flat and trending slightly down — confirming seller product quality is sound; the core pain point is fulfillment delays.

**Recommendations**:
- Proactively issue exclusive compensation vouchers to affected users during logistics disruptions — convert "passive negative reviews" into "active care."
- Push sellers to partner with multiple carriers (not only Correios) to reduce single-point-of-failure risk.

### 10.3 Review Classification Method & Accuracy

- **Method**: Regex-based rule classification covering Portuguese variants, categorizing into logistics issues, delivery praise, product quality, service, etc. Each review assigned one primary category.
- **Validation**: 200 randomly sampled reviews manually annotated.
  - Precision: **90.5%** (19/200 incorrectly classified)
  - Limitation: Single-label design — reviews covering multiple topics retain only primary topic.
  - ~8% of "general_negative" reviews are actual logistics complaints missed by the `delivery_problem` class; ~16% are product complaints. The 50.15% logistics negative review share is a **conservative estimate** — actual figure may be higher. This does not change the directional conclusion that "logistics is the top driver of negative reviews."

---

## 11. Action Priority Matrix

| Priority | Recommendation | Rationale / Implementation Path |
|---|---|---|
| **P1 — Immediate** | Implement 3-tier SLA system (Green Reward / Yellow Warning / Red Penalty) | Olist controls settlement payments and traffic allocation — can deploy directly with no additional cost |
| **P1 — Immediate** | Elevate repeat purchase rate to co-KPI alongside GMV; build user retention early-warning system | Internal reporting and KPI adjustment only — low cost, high strategic impact |
| **P1 — Immediate** | Show honest geo-tier estimated delivery times on order page | Reduces expectation gap → reduces "promise gap" complaints. Low technical cost |
| **P2 — 3 months** | MG province freight subsidy experiment (~2,000 BRL) to validate elasticity before scaling | Low-cost hypothesis validation; ROI model projects 53.6%–91.8% loss recovery (if hypothesis holds) |
| **P2 — 3 months** | Proactively reach top-20% lost VIPs (by M-value) with no-threshold SLA compensation vouchers | Lost VIPs previously spent 2.018M BRL; recovering 5% is already highly valuable |
| **P2 — 3 months** | Traffic algorithm prioritizes nearby sellers (same province or closest) | Implementable with existing geo and seller score data — no additional data procurement |
| **P3 — 6 months** | Dynamic freight restructuring: tiered free-shipping thresholds + SKU blocking for remote provinces | Block heavy/low-value products in remote provinces; surface high-value-density products — algorithmic not subsidy-based solution |
| **P3 — 6 months** | Start Electronics buying and marketing from early August (not November Black Friday) | Data shows Electronics September–October back-to-school peak; early positioning captures incremental GMV |
| **P4 — Medium-term** | Dark Store forward warehouse for core cities (SP); target < 3-day delivery | Requires significant capital and suitable 3PL partners — recommend waiting for MG/MA pilot data before committing |
| **P4 — Medium-term** | Nurture local sellers in Northeast; eliminate "South Supplies North" via local supply | Requires seller recruitment and incubation cycle — attract with traffic incentive policy |

> ⚠️ **Implementation note**: All recommendations above are implemented via Olist's controllable mechanisms — **seller incentives/constraints** (settlement, traffic, scoring) and **product features** (order page display, search algorithm). None require Olist to directly control logistics chains — fully consistent with the SaaS platform business model.

---

## 12. Appendix: SQL Code

### 12.1 Order-Level Table

```sql
SELECT
    ord.order_id,
    ord.customer_id,
    cus.customer_unique_id,
    ord.order_status,
    ord.order_purchase_timestamp,
    ord.order_approved_at,
    ord.order_delivered_carrier_date,
    ord.order_delivered_customer_date,
    ord.order_estimated_delivery_date,
    DATE(ord.order_purchase_timestamp)             AS order_date,
    EXTRACT(MONTH FROM ord.order_purchase_timestamp) AS order_month,
    cus.customer_city,
    cus.customer_state,
    ogd.geolocation_lng,
    ogd.geolocation_lat,
    item.item_cnt,
    item.product_cnt,
    pay.payment_value,
    item.total_product_price,
    item.total_freight,
    item.total_product_price + item.total_freight  AS order_gmv,
    shipping_limit_date,
    pay.payment_type,
    pay.payment_installments,
    DATEDIFF(
        ord.order_delivered_customer_date,
        ord.order_delivered_carrier_date
    )                                              AS delivery_days,
    DATEDIFF(
        ord.order_approved_at,
        ord.order_purchase_timestamp
    )                                              AS payment_confirmation_days

FROM olist_orders_dataset ord

LEFT JOIN olist_customers_dataset cus
    ON ord.customer_id = cus.customer_id

LEFT JOIN (
    SELECT
        order_id,
        MIN(shipping_limit_date)    AS shipping_limit_date,
        COUNT(*)                    AS item_cnt,
        COUNT(DISTINCT product_id)  AS product_cnt,
        SUM(price)                  AS total_product_price,
        SUM(freight_value)          AS total_freight
    FROM olist_order_items_dataset
    GROUP BY order_id
) item ON item.order_id = ord.order_id

LEFT JOIN (
    SELECT
        order_id,
        SUM(payment_value)          AS payment_value,
        MAX(payment_installments)   AS payment_installments,
        CASE WHEN COUNT(DISTINCT payment_type) > 1
             THEN 'mixed_payment'
             ELSE MAX(payment_type)
        END                         AS payment_type
    FROM olist_order_payments_dataset
    GROUP BY order_id
) pay ON pay.order_id = ord.order_id

LEFT JOIN (
    SELECT
        geolocation_zip_code_prefix,
        geolocation_city,
        geolocation_state,
        AVG(geolocation_lat) AS geolocation_lat,
        AVG(geolocation_lng) AS geolocation_lng
    FROM olist_geolocation_dataset
    GROUP BY geolocation_zip_code_prefix, geolocation_city, geolocation_state
) ogd
    ON  ogd.geolocation_zip_code_prefix = cus.customer_zip_code_prefix
    AND ogd.geolocation_city            = cus.customer_city
    AND ogd.geolocation_state           = cus.customer_state;
```

### 12.2 Product-Level Table

```sql
SELECT
    ord.order_id,
    ord.customer_id,
    ord.order_status,
    ord.order_purchase_timestamp,
    DATE(ord.order_purchase_timestamp)               AS order_date,
    EXTRACT(MONTH FROM ord.order_purchase_timestamp) AS order_month,
    ocd.customer_city,
    ocd.customer_state,
    oid.product_id,
    oid.seller_id,
    oid.order_item_id,
    oid.price                                        AS product_price,
    oid.freight_value                                AS product_freight,
    oid.price + oid.freight_value                    AS gmv,
    opay.payment_value,
    opd.product_category_name,
    opd.product_weight_g,
    opd.product_photos_qty,
    opd.product_description_lenght,
    opd.product_height_cm,
    opd.product_width_cm,
    pcn.product_category_name_english,
    CASE
        WHEN pcn.product_category_name_english IS NOT NULL
            THEN pcn.product_category_name_english
        WHEN opd.product_category_name = 'pc_gamer'
            THEN 'pc_gaming'
        WHEN opd.product_category_name = 'portateis_cozinha_e_preparadores_de_alimentos'
            THEN 'kitchen_prep_and_portables'
        WHEN opd.product_category_name = 'eletroportateis'
            THEN 'small_appliances'
        -- ... (additional category mappings) ...
        WHEN opd.product_category_name IS NOT NULL
            THEN opd.product_category_name
        ELSE 'uncategorized'
    END                                              AS product_category_name_english_full,
    opd.product_name_lenght,
    opd.product_description_lenght                   AS product_description_length,
    opd.product_photos_qty                           AS product_photo_count,
    osd.seller_zip_code_prefix,
    osd.seller_city,
    osd.seller_state

FROM olist_orders_dataset ord
LEFT JOIN olist_customers_dataset ocd       ON ord.customer_id    = ocd.customer_id
LEFT JOIN olist_order_items_dataset oid     ON oid.order_id       = ord.order_id
LEFT JOIN (
    SELECT order_id, SUM(payment_value) AS payment_value
    FROM olist_order_payments_dataset
    GROUP BY order_id
) opay                                      ON opay.order_id      = ord.order_id
LEFT JOIN olist_products_dataset opd        ON opd.product_id     = oid.product_id
LEFT JOIN (
    SELECT DISTINCT product_category_name, product_category_name_english
    FROM product_category_name_translation
) pcn                                       ON opd.product_category_name = pcn.product_category_name
LEFT JOIN olist_sellers_dataset osd         ON osd.seller_id      = oid.seller_id;
```

### 12.3 Customer Review Classification Table

**Review Category Keywords**

| Category | Trigger Keywords (Examples) | Scenarios |
|---|---|---|
| `delivery_problem` | não recebeu / atraso / demorou / perdido / extraviou / correios / prazo excedido | Not received, delayed, timeout, lost parcel |
| `delivery_speed` | antes do prazo / entrega rápida / chegou antes / rápido / pontual | Early arrival, fast delivery |
| `product` | defeito / quebrado / danificado / veio errado / diferente do anunciado | Product defect, wrong item, not as described |
| `service` | atendimento / vendedor / resposta / suporte / profissional | Customer service, communication, professionalism |
| `return_refund` | devolução / reembolso / troca / cancelamento / ressarcimento | Returns, refunds, exchanges |
| `price` | preço / valor / caro / barato / frete / parcela / desconto | Pricing, freight cost, installments |
| `packaging` | embalagem / caixa / pacote / amassado / bem embalado | Packaging condition |
| `website_experience` | site / aplicativo / app / rastreio / plataforma | Platform UX, tracking, purchase flow |

```sql
WITH review_base AS (
    SELECT
        review_id,
        order_id,
        review_score,
        review_creation_date,
        review_answer_timestamp,
        LOWER(REGEXP_REPLACE(review_comment_message, '[^a-zA-Záéíóúãõç ]', '')) AS clean_review,
        LOWER(review_comment_message) AS lower_comment
    FROM olist_order_reviews_dataset
    WHERE review_comment_message IS NOT NULL
      AND TRIM(review_comment_message) != ''
),
short_reviews AS (
    SELECT
        *,
        CASE
            WHEN LENGTH(clean_review) <= 2
              OR clean_review IN ('na', 'nc', 'ok', 'blz', 'top', 'show', 'legal', 'joia', 'okay')
              OR lower_comment REGEXP '(kkkk|aaaa|xxxx|tudo ok|tudo certo|sem comentários|nada a declarar)'
            THEN TRUE
            ELSE FALSE
        END AS is_short_meaningless
    FROM review_base
)
SELECT
    review_id,
    order_id,
    review_score,
    review_creation_date,
    review_answer_timestamp,
    CASE
        WHEN review_score >= 4 THEN 'positive'
        WHEN review_score = 3  THEN 'neutral'
        ELSE 'negative'
    END AS review_sentiment,
    clean_review,
    CASE
        -- Short/meaningless reviews
        WHEN is_short_meaningless THEN
            CASE
                WHEN review_score >= 4 THEN 'general_positive_short'
                WHEN review_score <= 2 THEN 'general_negative_short'
                ELSE 'neutral_no_opinion_short'
            END
        -- Delivery / logistics problems
        WHEN lower_comment REGEXP '(não recebeu|atraso|demorou|extraviou|perdido|correios|prazo excedido|transportadora|sedex)' THEN 'delivery_problem'
        -- Fast delivery (positive)
        WHEN lower_comment REGEXP '(antes do prazo|entrega rápida|chegou antes|rápido|pontual|cumpriu prazo)' THEN 'delivery_speed'
        -- Product quality
        WHEN lower_comment REGEXP '(defeito|quebrado|danificado|veio errado|diferente do anunciado|produto|qualidade)' THEN 'product'
        -- Service
        WHEN lower_comment REGEXP '(atendimento|vendedor|suporte|respondeu|profissional)' THEN 'service'
        -- Price
        WHEN lower_comment REGEXP '(preço|valor|caro|barato|frete|parcela|desconto)' THEN 'price'
        -- Packaging
        WHEN lower_comment REGEXP '(embalagem|caixa|amassado|bem embalado|mal embalado)' THEN 'packaging'
        -- Return/Refund
        WHEN lower_comment REGEXP '(devolução|reembolso|troca|cancelamento)' THEN 'return_refund'
        -- Website/App experience
        WHEN lower_comment REGEXP '(site|aplicativo|app|rastreio|plataforma)' THEN 'website_experience'
        -- Not yet used / tested
        WHEN lower_comment REGEXP '(ainda não usei|ainda não testei|não testei|não instalei)' THEN
            CASE
                WHEN review_score >= 4 THEN 'general_positive'
                WHEN review_score = 3  THEN 'neutral_no_opinion'
                ELSE 'general_negative'
            END
        -- General positive
        WHEN lower_comment REGEXP '(bom|ótimo|excelente|recomendo|gostei|perfeito|satisfeito)' THEN 'general_positive'
        -- Fallback
        ELSE
            CASE
                WHEN review_score >= 4 THEN 'general_positive'
                WHEN review_score = 3  THEN 'neutral_no_opinion'
                ELSE 'general_negative'
            END
    END AS review_category

FROM short_reviews;
```

---

*Report End*

---
**Related Resources**:
- 📊 [Tableau Dashboard](#) *(link pending)*
- 💻 [Jupyter Notebook Analysis](./olist_analysis_report.ipynb)
- 📁 [Dataset Source: Kaggle — Olist Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
