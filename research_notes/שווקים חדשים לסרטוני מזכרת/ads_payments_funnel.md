# Market-launch economics for SeamReel: paid social costs by country, payment habits, and diagnosing a zero-activation funnel

Research date: 2026-12-06. **Method caveat:** in this session the page-fetch tool was blocked by network policy (docs.stripe.com, paceads.com and balistro.com failed with ENOTFOUND). All findings below therefore come from web search result summaries and snippets, not full-page reads. The numbers are attributed to the URLs the search surfaced, but table columns could not be checked against the original pages. Treat every number as approximate, and re-verify the key ones (especially Stripe's Israel status and the Lebesgue/AdAmigo tables) before committing budget.

---

## Q1. Which countries give the best value (affluence relative to CPM)? Meta and TikTok benchmarks, and cost per 1,000 landing visitors

### Takeaway
Country-level benchmarks disagree by up to 1.5x (for example, US Meta CPM is $16 to $23 depending on the tracker), but the ranking is consistent. The US, UK, Canada, Australia and Saudi Arabia are the expensive markets. Israel ($7.5), the Netherlands ($8.6), Sweden ($8.1), Germany (~$9), Korea ($5.8) and Japan ($6.7) are high-income markets with mid-range CPMs. Poland, Mexico, Chile, Colombia, Brazil, Turkey, Argentina, Thailand, the Philippines and India are 3 to 10x cheaper per visitor. Israel itself is not an expensive market, so cost per click did not cause zero activation.

### Cited Findings

**Meta (Facebook/Instagram) CPM by country, USD**

| Country | Meta CPM (source, date) | Second source |
|---|---|---|
| US | $16.08 (Lebesgue ecommerce data via [Paceads 2026](https://paceads.com/research/meta-ads-statistics-2026)) | $20.48 ([Madgicx, "2025 data"](https://madgicx.com/blog/facebook-ads-cost); [Neal Schaffer 2026](https://nealschaffer.com/facebook-ads-cost/)); $23.42 (Superads, via [Balistro 2026](https://www.balistro.com/benchmarks/meta-ads-cost)); ~$23 ([AdAmigo 2026](https://www.adamigo.ai/blog/meta-ads-cpm-cpc-benchmarks-by-country-2026)); $19.66 ([Vaizle](https://insights.vaizle.com/facebook-ads-cost/)) |
| Canada | $14.03 ([Madgicx](https://madgicx.com/blog/facebook-ads-cost)) | |
| Australia | $11.04 ([Madgicx](https://madgicx.com/blog/facebook-ads-cost)) | |
| UK | $10.31 ([Neal Schaffer](https://nealschaffer.com/facebook-ads-cost/)) | $23.79 ([Vaizle](https://insights.vaizle.com/facebook-ads-cost/), an outlier and less consistent with other sources) |
| Germany | ~$9.05 (likely Lebesgue) / €8.98 / €14.8 (Superads, mean of monthly medians) ([Hulkgrowth, Europe 2026](https://hulkgrowth.com/blog/meta-ads-cpm-by-country/)) | $10.05 ([Neal Schaffer](https://nealschaffer.com/facebook-ads-cost/)) |
| Netherlands | $8.58 (Lebesgue via [Paceads](https://paceads.com/research/meta-ads-statistics-2026)) | Superads did not report NL ([Hulkgrowth](https://hulkgrowth.com/blog/meta-ads-cpm-by-country/)) |
| Sweden | $8.12 (Lebesgue via [Paceads](https://paceads.com/research/meta-ads-statistics-2026)) | $9.10 ("Tier 2"; methodology unclear, surfaced in the [same search](https://adsuploader.com/blog/facebook-ads-cost)) |
| Spain | ~€7.6 (Superads, mean of monthly medians, [Hulkgrowth](https://hulkgrowth.com/blog/meta-ads-cpm-by-country/)) | |
| Poland | $5.55 ([Paceads](https://paceads.com/research/meta-ads-statistics-2026)) | $3.50–$5.50 ([Adligator 2026](https://adligator.com/blog/meta-ads-cpm-by-country-benchmarks)) |
| Israel | **$7.48** ([Lebesgue 2026 ecommerce benchmarks](https://lebesgue.io/facebook-ads/facebook-cpm-by-country)) | none found |
| Saudi Arabia | $12.01 ([Lebesgue](https://lebesgue.io/facebook-ads/facebook-cpm-by-country)) | |
| UAE | $10.00 ([Paceads](https://paceads.com/research/meta-ads-statistics-2026)) | $6.50, "Tier 2" ([AdAmigo](https://www.adamigo.ai/blog/meta-ads-cpm-cpc-benchmarks-by-country-2026)); $7.47 ([Vaizle](https://insights.vaizle.com/facebook-ads-cost/)) |
| Japan | $6.73 ([Paceads](https://paceads.com/research/meta-ads-statistics-2026)) | |
| South Korea | $5.80 ([Lebesgue](https://lebesgue.io/facebook-ads/facebook-cpm-by-country)) | |
| Mexico | $3.92 ([Paceads](https://paceads.com/research/meta-ads-statistics-2026)) | $4.50 ([AdMakeAI](https://admakeai.com/blog/cost-per-impression-cpm-explained)); $5.54 ([Neal Schaffer](https://nealschaffer.com/facebook-ads-cost/)) |
| Philippines | $3.40 ([Paceads](https://paceads.com/research/meta-ads-statistics-2026)) | $3.50 ([AdMakeAI](https://admakeai.com/blog/cost-per-impression-cpm-explained)) |
| Turkey | $2.00–$4.40 ([Stackmatix 2026](https://www.stackmatix.com/blog/facebook-ads-cpm-by-country-2026)) | $2.00–$3.50 ([Adligator](https://adligator.com/blog/meta-ads-cpm-by-country-benchmarks)) |
| Brazil | $2.63 ([Paceads](https://paceads.com/research/meta-ads-statistics-2026)) | $4.20 ([AdMakeAI](https://admakeai.com/blog/cost-per-impression-cpm-explained)); $0.86 ([Madgicx](https://madgicx.com/blog/facebook-ads-cost)), a likely outlier |
| Chile | $2.44 ([Lebesgue](https://lebesgue.io/facebook-ads/facebook-cpm-by-country)) | |
| Argentina | $1.40–$3.60 ([Stackmatix](https://www.stackmatix.com/blog/facebook-ads-cpm-by-country-2026)) | $1.50–$3.00 ([Adligator](https://adligator.com/blog/meta-ads-cpm-by-country-benchmarks)) |
| Thailand | $1.20–$3.20 ([Stackmatix](https://www.stackmatix.com/blog/facebook-ads-cpm-by-country-2026)) | $2.50–$4.00 ([Adligator](https://adligator.com/blog/meta-ads-cpm-by-country-benchmarks)) |
| Colombia | $2.00 ([Lebesgue](https://lebesgue.io/facebook-ads/facebook-cpm-by-country)) | |
| India | $1.36 (Lebesgue via [Paceads](https://paceads.com/research/meta-ads-statistics-2026)) | $2.70 ([Madgicx](https://madgicx.com/blog/facebook-ads-cost)) |

- Global Meta average CPM for 2025 is given as $13.48 ([Neal Schaffer](https://nealschaffer.com/facebook-ads-cost/)). Superads' all-advertiser worldwide average is about $20.59 (via [Balistro](https://www.balistro.com/benchmarks/meta-ads-cost)). Superads covers all verticals and Lebesgue covers ecommerce only, so the two are not directly comparable ([Hulkgrowth](https://hulkgrowth.com/blog/meta-ads-cpm-by-country/)).
- Lebesgue's methodology is weak. A reviewer says it "publishes neither its sample size, nor its period, nor whether these are medians or averages," and another calls the ordering "more reliable than the absolute values" (surfaced in a search over [Lebesgue](https://lebesgue.io/facebook-ads/facebook-cpm-by-country) and [Adculator](https://adculator.com/benchmarks/facebook-cpm-by-country/)).
- Meta CPC by country: AdAmigo gives US CPC at **$2.69** and Nigeria at $0.12. The rest of its country CPC table was truncated in search results ([AdAmigo 2026](https://www.adamigo.ai/blog/meta-ads-cpm-cpc-benchmarks-by-country-2026)).

**TikTok**
- TikTok CPM rose about 16% in 2025 but stayed below Meta's (~$13.26 vs ~$14.19, by Influee's measure). 2025 median CPM by industry ranged from ~$3.79 (sports/outdoors) to $6.33 (food & beverage) ([Influee 2026](https://influee.co/blog/tiktok-ads-benchmarks)).
- Triple Whale median TikTok CPM was $4.25 for apparel/footwear and $3.83 for beauty/personal care, from 6,000+ stores ([Triple Whale 2025](https://www.triplewhale.com/reports-guides/tiktok-benchmarks)).
- Gupta Media's February 2025 tracker put TikTok average CPM at $2.62 and cost per link click at $0.30 ([Gupta Media](https://guptamedia.com/insights/tiktok-ads-cost)).
- TikTok by country: US $6.80–$12.40 CPM and $0.60–$1.40 CPC; India $0.60–$2.20 CPM and $0.08–$0.30 CPC ([Stackmatix 2026](https://stackmatix.com/blog/tiktok-ads-cost-by-country-2026), with about 20 countries in ranges). Agrowth gives US $8–$16, UK $7–$14 and Canada $6–$12 ([Agrowth 2026](https://agrowth.io/blogs/tiktok-ads/tiktok-ads-benchmarks)). Neither publishes a verifiable methodology.
- LATAM and Southeast Asia have lower TikTok CPM/CPC than North America and Europe ([MarketingLTB](https://marketingltb.com/?p=2799)).

### Inferences
- **Rough cost per 1,000 landing visitors.** Formula: CPM ÷ (link CTR × landing-page-view rate). The assumptions are **not sourced**: a 1.0% link CTR (typical for cold Meta traffic) and 70% of link clicks becoming actual landing-page loads. That gives a multiplier of ~143 × CPM. With a 1.5% CTR, divide the results by 1.5.

| Country | CPM used | ≈ $ per 1,000 landing visitors |
|---|---|---|
| US | $16–23 | $2,300–3,350 |
| Saudi Arabia | $12.0 | ~$1,715 |
| UK | $10.3 | ~$1,475 |
| UAE | $6.5–10 | $930–1,430 |
| Germany | ~$9–10 | $1,290–1,435 |
| Netherlands | $8.6 | ~$1,225 |
| Spain | ~$8.2 (€7.6) | ~$1,170 |
| Sweden | $8.1 | ~$1,160 |
| **Israel (baseline)** | $7.5 | **~$1,070** |
| Japan | $6.7 | ~$960 |
| South Korea | $5.8 | ~$830 |
| Poland | $3.5–5.5 | $500–795 |
| Mexico | $3.9–4.5 | $560–645 |
| Philippines | $3.4 | ~$485 |
| Turkey | ~$3 (midpoint) | ~$430 |
| Brazil | $2.6–4.2 | $375–600 |
| Argentina | ~$2.5 (midpoint) | ~$355 |
| Chile | $2.4 | ~$350 |
| Thailand | ~$2.2–3.2 | $315–460 |
| Colombia | $2.0 | ~$285 |
| India | $1.4–2.7 | $195–385 |

- **Value ranking (affluence vs. CPM).** GDP-per-capita figures were not collected in this research, so this ranking is qualitative and draws on the general knowledge that NL, SE, DE, JP, KR and IL are high-income and US, UK, SA and AE are also high-income. On that basis, the best "rich but not US-priced" markets are **Netherlands, Sweden (and likely the other Nordics), Germany, Japan and South Korea**. Their CPMs are 35–60% below the US. **Poland and Chile** are upper-middle/high-income markets at roughly a third of US CPM. **Mexico, Brazil, Colombia and the Philippines** are cheap for traffic, but purchasing power and payment methods are bigger hurdles for a paid product. They are better as low-cost places to validate the funnel than as revenue markets. The **US and UK** have the highest willingness to pay for "tribute video" products, but they are 2–3x Israel's cost per visitor.
- Visitor cost does not explain SeamReel's result. At ~$1,070 per 1,000 Israeli visitors, Israel is mid-priced. A broken funnel would also be broken in any new country, so the country choice should come after the funnel fix (see Q3).
- Language and cultural fit (Japanese, Korean and Turkish need full localization) probably matter more than the CPM differences. This is not researched here.

### Gaps
- No reliable country figures found for **France, Italy, Portugal, Greece, Norway, Denmark, Finland or Malaysia**. Revealbot/Bïrch, AdEspresso, Statista and Varos country tables did not surface in searches.
- No **country-level Meta CTR** data was found. Without it, the cost-per-visitor table depends on an assumed 1% CTR.
- TikTok country data comes only from vendor blogs with undisclosed samples. It is wide-range and low-confidence.
- Superads figures may be in EUR or USD depending on the page; the currency could not be verified because the page fetch was blocked.

---

## Q2. Which payment methods are must-haves per region, and what can an Israeli business actually use?

### Takeaway
An Israeli-registered company most likely **cannot open a Stripe account directly**, because Israel is not on Stripe's supported-country list per 2024–2026 Israeli sources, though one 2024 source disputes this. **Lemon Squeezy closed to new sellers in Nov 2026.** **Paddle (merchant of record) accepts Israeli sellers** per third-party 2026 comparisons, and supports Pix, iDEAL, BLIK, UPI (early access), Korean local cards, PayPal, Apple Pay and Google Pay. That makes Paddle, or a similar MoR such as Polar or Dodo, the practical default. Cards plus Apple Pay/Google Pay plus PayPal cover the US, UK, Israel, Japan (mostly) and much of Western Europe. **Pix (Brazil), iDEAL (Netherlands), BLIK (Poland) and UPI (India) are must-haves**, because each carries 40–75% of online payments in its market.

### Cited Findings
**Market shares of local methods**
- **Israel:** cards were ~70% of purchases in 2022, and Apple Pay is among the popular wallets ([Stripe, "Payments in Israel"](https://stripe.com/resources/more/payments-in-israel)).
- **Brazil:** Pix had ~42% of 2025 ecommerce value vs. cards ~41%, becoming the top online method in 2025. Other estimates put it at ~40%, with a projection of ~51% of transactions by 2027 ([Gr4vy 2026](https://gr4vy.com/posts/payment-methods-by-country-2026-what-dominates-each-market-and-how-to-accept-them/); [ESW](https://esw.com/blog/cross-border-payment-methods-a-market-by-market-guide-for-conversion-rate-optimization/)). Exactly which of these URLs carries which figure could not be confirmed.
- **Netherlands:** iDEAL had ~71% of 347M online purchases in 2025, per the Dutch Payments Association as cited in the same search set ([Gr4vy](https://gr4vy.com/posts/payment-methods-by-country-2026-what-dominates-each-market-and-how-to-accept-them/); [ESW](https://esw.com/blog/cross-border-payment-methods-a-market-by-market-guide-for-conversion-rate-optimization/)).
- **Poland:** 64% of Poles use BLIK to pay online. Worldpay puts account-to-account payments (mostly BLIK) at ~70% of ecommerce value ([Gr4vy](https://gr4vy.com/posts/payment-methods-by-country-2026-what-dominates-each-market-and-how-to-accept-them/); [The FinRate](https://thefinrate.com/local-payment-methods-by-country-a-global-merchants-cheat-sheet)).
- **India:** UPI-based methods have ~68% of online value (Worldpay), or ~75% of ecommerce volume by another count ([Transactbridge](https://www.transactbridge.com/blog/local-payment-methods); [Gr4vy](https://gr4vy.com/posts/payment-methods-by-country-2026-what-dominates-each-market-and-how-to-accept-them/)).
- **Japan (2024):** credit cards 63%, digital wallets 15%, cash 8%, BNPL 3%. Konbini is "popular" but has no quantified share ([Netguru](https://www.netguru.com/blog/e-commerce-top-countries)).

**Stripe**
- Pix on Stripe is available to businesses in BR (invite-only) and US. OXXO is available only to MX businesses. iDEAL (EUR) is available to businesses in the EU, AU, CA, HK, JP, MX, NZ, SG and US. BLIK (PLN) is available in a list of mostly European countries **that does not include Israel** ([Stripe payment-method support](https://docs.stripe.com/payments/payment-methods/payment-method-support?locale=en-GB); [Stripe Pix page](https://stripe.com/payment-method/pix)).
- Klarna via Stripe is listed for Australia, Canada, most of Europe, NZ, UK and US, **not Israel** ([Stripe invoicing payment methods](https://docs.stripe.com/invoicing/payment-methods)).
- **Stripe Managed Payments** (Stripe's own MoR offering) auto-enables cards, Apple Pay, Google Pay and Link. Klarna there is US-customer/USD-only ([Stripe Support](https://support.stripe.com/questions/payment-method-configurations-for-managed-payments)).
- **Israel eligibility is disputed.** "Stripe is not supported in Israel." Israelis use it only via a US LLC with an EIN, US address, phone and bank account ([Route38, Sept 2024](https://blog.route38.co.il/2024/09/03/accepting-payment-for-your-israeli-business/)). Israel is not on Stripe's supported-countries list, and Shopify Payments is not available there either ([Daniel Mashkov, 2026](https://danielmashkov.com/insights/website-payment-integration-israel)). The opposing claim: Israeli businesses can open a Stripe account ([LinkedIn, 2024](https://www.linkedin.com/pulse/how-use-stripe-israel-mazino-oyolo-wn2rf)). This is older and less authoritative.

**Paddle**
- Paddle added Pix in LATAM. UPI was rolling out to an early-access cohort in India ([Paddle, Spring 2025 updates](https://www.paddle.com/blog/paddle-forward-april-2025-product-updates); [Fall 2025 updates](https://www.paddle.com/blog/paddle-forward-november-2025-product-updates)).
- Paddle's docs list Apple Pay, Google Pay, PayPal, iDEAL, UPI, Pix "and more" ([Paddle for AI companies](https://developer.paddle.com/get-started/how-paddle-works/ai-companies/)). A review counts **18 methods including Pix, UPI, iDEAL, BLIK and Korean local cards** ([Payment Processing Guide](https://www.paymentprocessingguide.com/processor/paddle)). A 2026 comparison adds Alipay and WeChat Pay, and iDEAL | Wero ([Tiun 2026](https://tiun.io/blog/best-merchant-of-record-saas)).
- **Seller eligibility:** Paddle accepts sellers from everywhere except 28 listed countries/regions, and Israel is "not on the unsupported list." Israel is also listed as supported by Polar, Dodo Payments, Gumroad and Whop ([FounderPayouts, checked 2026-11-03](https://founderpayouts.com/guides/paddle-alternatives/); [AgentaOS](https://agentaos.ai/answers/which-merchant-of-record-pays-out-to-my-country)). These are secondary sources; confirm with Paddle.

**Lemon Squeezy**
- Lemon Squeezy's supported-countries page lists Israel for bank payouts ([Lemon Squeezy docs](https://docs.lemonsqueezy.com/help/getting-started/supported-countries)). However, third-party guides report it **closed to new sellers on Nov 16, 2026** and stops processing on **31 March 2027** ([GetPaidAtlas](https://getpaidatlas.com/guides/lemon-squeezy-shutting-down-alternatives); [MerchantOfRecordFinder](https://www.merchantofrecordfinder.com/blog/lemon-squeezy-shutting-down)). This is secondary; verify.

**Merchant of record and VAT**
- An MoR (Lemon Squeezy, Paddle) is the seller of record. It handles payment, fraud and sales tax/VAT and pays out net ([search summary of Lemon Squeezy docs](https://docs.lemonsqueezy.com/help/getting-started/supported-countries)). Paddle's MoR model is for software and digital products, not physical goods ([FounderPayouts](https://founderpayouts.com/guides/paddle-alternatives/)). A self-serve video-generation service is a digital product and should fit.

### Inferences
- **Recommended stack:** Paddle (or another MoR such as Polar or Dodo) as the primary processor. It solves three problems at once: Israeli company eligibility, local methods in new markets, and EU/UK/other VAT collection and remittance. Expect a higher fee than raw Stripe; fees were not researched here. Keep the existing Israeli processor (e.g., Tranzila/Cardcom/Meshulam types) for ILS sales. Those providers were not researched here.
- **Must-haves by region,** based on the cited shares where available and otherwise flagged as unverified prior knowledge:
  - US, UK, Canada, Australia, Israel: cards, Apple Pay, Google Pay, PayPal.
  - Netherlands: **iDEAL**, cited ~71%.
  - Poland: **BLIK**, cited 64–70%.
  - Brazil: **Pix**, cited ~42%. Cards with installments ("parcelado") are also important (unverified).
  - India: **UPI**, cited 68–75%.
  - Germany: PayPal and Klarna/SEPA are commonly considered must-haves (**unverified in this research**).
  - Nordics: Swish (SE), Vipps MobilePay (NO/DK/FI) and Klarna are widely used (**unverified, no share found**), and none is confirmed on Paddle.
  - Mexico: OXXO is significant for unbanked buyers (**unverified share**). On Stripe it requires a Mexican entity, and Paddle support was not confirmed.
  - Colombia: PSE (**unverified**).
  - Philippines: GCash; Thailand: PromptPay (**unverified, no support confirmed for Israeli sellers**).
  - Japan: cards (63%) cover most buyers. Konbini and PayPay are optional for a first test.
- **Practical implication:** for an Israeli MoR-based seller, the realistic "fully covered" new markets are the **US, UK, Germany, Netherlands, Poland, Brazil, Japan and Korea**. Mexico, Colombia, the Philippines, Thailand and the Nordics may have card-only coverage, which loses some buyers.
- **VAT:** with an MoR, SeamReel does not need to register for EU OSS/UK VAT itself. Selling directly (non-MoR) to EU consumers would normally trigger EU VAT on digital services from the first euro (standard EU rule, not verified in this research). This is a strong reason to use an MoR for a small team.

### Gaps
- Official Stripe supported-country page and Paddle seller-country list could not be fetched (network block). **Israel eligibility for Stripe and Paddle must be confirmed directly.**
- No sourced shares for OXXO, PSE, Boleto, Swish, Vipps/MobilePay, Klarna (DE/Nordics), GCash, PromptPay, Konbini or PayPay.
- Paddle's full payment-method-by-country matrix was not retrieved (e.g., whether OXXO, GCash, PromptPay, Swish or Konbini are supported).
- Paddle, Polar and Dodo fees, payout timing to Israeli banks, and Israeli VAT treatment of exported digital services were not researched.

---

## Q3. What most likely caused "traffic but zero creation attempts," and how should it be tested before spending in a new country?

### Takeaway
A literal **zero** uploads from a meaningful number of paid visitors is a statistical red flag. If even 1–2% of real visitors normally start uploading, zero out of a few hundred is very unlikely by chance. So the cause is almost certainly a **hard blocker, not local competition**. The likely candidates, in rough order:
1. Junk traffic: a Traffic/Link-Clicks objective sending budget to Audience Network or accidental clicks.
2. Broken or untracked upload/signup flow, especially in Facebook/Instagram in-app browsers on mobile.
3. A high-friction first step, such as forced signup, a "20+ photos" requirement or privacy fears, before any value is shown.
4. Message mismatch between ad and page.

Competition lowers conversion; it does not produce a flat zero. Fix and validate the funnel in Israel, or in a cheap test market, before spending in a new country.

### Cited Findings
**Traffic quality and ad objective**
- Audience Network is prone to "higher rates of accidental clicks and lower-quality traffic" than FB/IG feeds. One marketer reports that optimizing for link clicks or landing-page views "sent nearly all of my budget to that placement" ([Jon Loomer, Audience Network](https://www-jonloomer-com.translate.goog/should-meta-advertisers-ever-use-the-audience-network-placement/?_x_tr_sl=en&_x_tr_tl=es&_x_tr_hl=es&_x_tr_pto=tc); [ClickCease](https://www.clickcease.com/blog/why-does-my-site-analytics-show-fewer-visits-than-meta-reports-as-clicks/)).
- Traffic campaigns optimize for people who click, "often bots or accidental clickers," not purchase intent, and "the algorithm doesn't care what those people do after clicking." The suggested fixes are to turn off Audience Network, optimize for landing-page views rather than link clicks, and use the Sales/conversion objective ([Jon Loomer, "Don't assume intent"](https://www.jonloomer.com/assume-intent-meta-ads/); [Jon Loomer, algorithm](https://www.jonloomer.com/meta-ads-algorithm/); [TryCrush](https://trycrush.ai/blog/mastering-facebook-traffic-campaigns-strategy-setup); [Daniel Iloh](https://www.danieliloh.com/executive-summary-the-fundamental-rule-of-meta-campaign-objectives/)).
- High click counts with few landing-page views usually mean accidental taps or a weak page. Slow page speed or broken redirects widen the gap between Meta-reported clicks and analytics sessions ([ClickCease](https://www.clickcease.com/blog/why-does-my-site-analytics-show-fewer-visits-than-meta-reports-as-clicks/)).
- An Adalytics finding that Audience Network invalid-traffic rates can reach 67% is cited secondhand ([ClickFortify](https://www.clickfortify.com/blog/meta-ads-click-fraud)). This is **unverified against the original report**.

**Landing-page conversion benchmarks**
- Unbounce 2024 Conversion Benchmark Report: **median landing-page conversion 6.6%** across 41,000+ pages and 57M+ conversions. Industry medians range from **3.8% (SaaS)** to 12.3% (events/entertainment) ([Unbounce](https://unbounce.com/conversion-benchmark-report/?trk=s-bl); [MarketingProfs](https://marketingprofs.com/charts/2024/52374/landing-page-conversion-benchmarks)). The 2020 edition had a 3.2% median ([Unbounce 2020](https://unbounce.com/conversion-benchmark-report-2020/)).
- 82.9% of landing-page visitors are on mobile, but desktop converts better (12.1% vs 11.2% average). Another write-up puts the gap at about 8% ([Search Engine Journal](https://searchenginejournal.com/new-report-reveals-an-8-mobile-landing-page-conversion-gap/557513); [Colorlib](https://colorlib.com/wp/landing-page-statistics/)).

**Consumer AI photo/video apps: activation and paywall evidence** (vendor case studies; treat as directional)
- Halo AI reportedly reached a **16.5% paywall conversion** by triggering the paywall *after* the user uploads a photo, which is a high-intent moment. This is secondary, attributed to RevenueCat ([Stormy.ai 2026](https://stormy.ai/blog/halo-ai-paywall-experiments-superwall-2026)).
- Portix (AI video) found its first-time trial output didn't show off the premium version. Reworking onboarding to show value roughly **doubled subscription rate** ([PaywallPro case](https://www.paywallpro.app/caseDetail/8-ai-video-generator-portix)).
- LookLab AI's campaign conversion rose from 8.3% to 15.0% after testing a free trial plus a higher weekly price ([Superwall](https://superwall.com/case-studies/looklab-ai)).
- Glam AI ran 23 paywall tests in a month. A variant with +25% purchase conversion was killed because it raised refunds, so revenue per user is a better decision metric than raw conversion ([Adapty](https://adapty.io/blog/glam-ai-paywall-tests/)).
- Pixelcut saw a +16% subscriber lift from a paywall A/B test ([RevenueCat](https://www.revenuecat.com/customers/pixelcut)).

### Inferences
- **Statistical sanity check (own calculation):** if the true visitor-to-upload-start rate were 2%, the chance of zero starts in 300 genuine visitors is 0.98^300 ≈ 0.2%. At 1%, zero in 300 is about 5%. So zero activation from several hundred visitors means one of three things: (a) most "visitors" were not real or engaged, (b) upload start is broken or not tracked, or (c) the first step is a wall almost nobody climbs.
- **Ranked hypotheses and how to check each:**
  1. **Junk traffic.** Check the campaign objective (Traffic/Link Clicks is suspect) and the placement breakdown (Audience Network share). Compare Meta link clicks vs landing-page views vs GA4/server sessions, and look at average engagement time, scroll depth and bounce in GA4 or session recordings (Microsoft Clarity/Hotjar). Session times under ~3 seconds and no scrolling point to accidental or bot traffic.
  2. **Broken flow in in-app browsers.** Most Meta traffic opens in the Facebook/Instagram in-app browser on mobile. **Unverified hypothesis, worth testing first:** Google OAuth sign-in is blocked inside embedded webviews ("disallowed_useragent"), and file pickers and multi-select uploads can behave differently in in-app browsers. Test by clicking your own ad on iOS and Android inside Instagram and Facebook and trying to complete an upload.
  3. **Tracking failure.** The Pixel/CAPI may not fire an "upload_started" or "add_photos" event, so "zero" may be a measurement artifact. Verify with Meta Events Manager Test Events, GA4 DebugView and server logs (count actual upload API calls).
  4. **Friction before value.** Signup before upload, a "20+ photos" minimum, uploading kids' photos without visible privacy assurances, and no sample output above the fold all push people away. The case studies above (Halo, Portix) show conversion jumps when value is shown before the ask.
  5. **Ad–landing mismatch.** An emotional "mom/child growing up" ad that lands on a generic tool homepage, possibly in a different language or with a different visual, loses visitors.
  6. **Local competition** is the least likely cause of *zero*. It would show up as lower conversion, not none.
- **Diagnostic checklist** (do all before spending in a new country):
  - [ ] Campaign objective = Sales/Leads optimized on a real event (e.g., `UploadStarted` custom conversion), not Traffic/Link Clicks.
  - [ ] Audience Network and Messenger placements off for the test; check the placement breakdown of past spend.
  - [ ] Meta link clicks vs landing-page views vs GA4 sessions reconciled (a gap over 30–40% suggests accidental clicks or a slow page).
  - [ ] Session recordings (Clarity, free) on 50+ paid sessions: did anyone scroll, tap "Create," or reach the upload screen?
  - [ ] End-to-end test from an ad click inside FB/IG in-app browsers on iOS and Android: signup works (no Google-OAuth webview block), photo picker opens, multi-select works, upload completes on 4G.
  - [ ] Pixel and CAPI events fire for ViewContent, StartUpload, UploadComplete, PreviewGenerated, InitiateCheckout and Purchase, with deduplication. Check in Events Manager Test Events.
  - [ ] Mobile page speed: LCP under 2.5s on 4G (standard Core Web Vitals threshold, not separately sourced here), and no heavy autoplay hero video blocking render.
  - [ ] Above the fold: a 10–15 s sample reel that autoplays muted, a headline matching the ad's promise ("Turn your child's photos into a growing-up video"), and one CTA ("Try it free – upload photos").
  - [ ] Upload without account creation; ask for email only to deliver the preview. Minimum photos reduced to 5–10 for a free preview ("add more later").
  - [ ] Privacy and trust near the upload button: "Photos are private, never used for training, auto-deleted after X days," payment badges, real customer testimonials or sample reels, contact via WhatsApp, refund guarantee.
  - [ ] Pricing visible but below the sample (anchor: "from $X, free watermarked preview").
  - [ ] **Free watermarked preview** (or a 15-second teaser) before payment, with the paywall triggered after upload or preview (the Halo AI pattern).
- **Targets to judge a fixed funnel:** landing CTA click-through 10–25% (unsourced rule of thumb; Unbounce's 6.6% median is for a full conversion). Upload start ≥3–5% of landing visitors. Preview-to-paid ≥5–15% (the case studies report 8–16.5% paywall conversion in app contexts).
- **Cheap validation plan** (per country, $300–500):
  1. **Week 0, free:** fix the checklist items in Israel and do an internal in-app-browser QA pass.
  2. **Fake-door / smoke test ($300–500 per country, 5–7 days).** Use a localized landing page with sample reels, price and a "Create my video" button. Clicking leads to an email/WhatsApp capture ("We're launching in your country – get early access + 50% off"), or a real upload. Run a Meta Sales/Leads objective, FB+IG feeds and Reels only, women 25–55 (parents) or 35–65 (gifting for grandparents), 2–3 creatives, each showing an actual output video.
     - Budget math (from Q1 table): $400 buys ~375 landing visitors in Israel, ~500–600 in the Netherlands/Sweden/Germany (at ~$1,100–1,300 per 1,000), ~650–1,100 in Brazil/Mexico/Poland, and ~1,100–1,400 in Colombia/Chile.
     - Pass criteria: CTA click ≥10%, email/upload ≥3%, cost per lead below ~1/3 of planned price.
  3. **Concierge/manual MVP:** for leads (or a "Send us 10 photos on WhatsApp" CTA via Click-to-WhatsApp ads), have a team member produce the video by hand with the existing engine. Send a watermarked preview and ask for payment by payment link. This tests willingness to pay and the emotional hook without any product UX, which isolates product/market demand from UX bugs.
  4. **Real-product test in the 1–2 best countries:** only after the fake door passes, run $500–1,000 on a Sales objective optimized for UploadStarted, then Purchase.
  5. Use Israel itself as a control. If the fixed funnel gets uploads in Israel, the original problem was the funnel, not the market.

### Gaps
- No published benchmark was found for a **visitor-to-upload rate for web-based consumer creative tools** (e.g., photo-to-video or AI headshot sites). The cited activation and paywall figures are app-based vendor case studies.
- No source was found with **watermarked-preview vs. no-preview A/B results**.
- Baymard data on forced account creation, CXL research on above-the-fold demos, and Google data on mobile load-time abandonment were not retrieved (searches limited; page fetch blocked). The checklist items on these points are best practice, not cited.
- No data was found on how much privacy concerns about **uploading children's photos** deter users, or on Meta's policies for ads targeting parents with children's imagery.
- The Adalytics Audience Network invalid-traffic figure (67%) is unverified.
- The Google OAuth in-app webview block is stated from general knowledge, not a source retrieved here. Verify against Google's developer documentation.
