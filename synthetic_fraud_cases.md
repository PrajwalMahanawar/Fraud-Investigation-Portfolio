# Synthetic Fraud Investigation Casebook

This casebook contains 25 synthetic fraud investigation cases. Each case documents the transaction history reviewed, the method used to assess the activity, the suspicious behaviour identified, the reason it was considered suspicious, the escalation decision, and the final investigation finding.

## Investigation Review Method Used Across Cases

The cases use a consistent review method so each decision can be explained clearly:

1. **Review transaction history:** Examine recent transactions, older baseline behaviour, channel, merchant type, geography, amount, timing, declines, refunds, cash movement, and payee changes.
2. **Compare against customer profile:** Compare activity to normal spend, expected income, account age, business type, geography, travel history, prior disputes, and stated account purpose.
3. **Check behaviour pattern:** Look for velocity, impossible travel, new devices, new payees, large cash movement, repeated sub-threshold activity, rapid fund movement, returned payments, and unusual merchant categories.
4. **Assess fraud or AML typology:** Map the behaviour to known risk types such as account takeover, card testing, mule activity, scam victimization, first-party fraud, elder exploitation, structuring, or merchant abuse.
5. **Make escalation decision:** Escalate when the pattern shows strong fraud/AML indicators, financial loss risk, customer harm risk, regulatory concern, or recoverability urgency.
6. **Document findings:** Record the exact pattern, why it is unusual, recommended actions, and any limits or assumptions.

```mermaid
flowchart TD
    A["Alert or case opened"] --> B["Review recent transaction history"]
    B --> C["Compare with historical baseline and customer profile"]
    C --> D{"Does activity deviate from expected behaviour?"}
    D -- "No" --> E["Document no escalation and continue monitoring"]
    D -- "Yes" --> F["Identify suspicious indicators"]
    F --> G["Map to fraud, scam, AML, or first-party typology"]
    G --> H{"Is risk high, urgent, or regulatory?"}
    H -- "Yes" --> I["Escalate to Fraud, AML, or specialist team"]
    H -- "No" --> J["Monitor or request additional information"]
    I --> K["Document findings, rationale, and recommended controls"]
    J --> K
```

## Case 01: Rapid Card Testing Before High-Value Purchase

**Transaction history reviewed:**  
- 2026-05-04 09:12: $1.00 online authorization at digital goods merchant  
- 2026-05-04 09:14: $1.00 online authorization at second digital merchant  
- 2026-05-04 09:17: $2.49 declined transaction at gaming platform  
- 2026-05-04 09:25: $1,248.90 approved electronics purchase  
- Prior 90 days: grocery, fuel, phone bill, and utility payments, usually below $150 per transaction  
- No prior purchases at the digital goods merchants or high-value electronics merchant

**Review method used:**  
The review focused on transaction velocity, merchant category changes, authorization amounts, decline behaviour, and comparison with the customer's 90-day spending baseline. The small authorizations were grouped by timestamp and channel to determine whether they formed a testing pattern.

**Suspicious behaviour identified:**  
Several very small online authorizations occurred within five minutes, followed by a high-value online electronics purchase. The activity shifted suddenly from normal domestic daily spending to digital goods and electronics.

**Why it was considered suspicious:**  
Small-dollar online transactions are often used to test whether stolen card credentials are valid. The later electronics purchase is high risk because electronics are easy to resell. The short time gap between test transactions and the larger purchase suggests one connected fraud sequence rather than ordinary customer shopping.

**Flow chart:**  
```mermaid
flowchart LR
    A["Small $1 authorizations"] --> B["One small decline"]
    B --> C["Large electronics purchase"]
    C --> D{"Matches customer baseline?"}
    D -- "No" --> E["Likely card testing followed by fraud purchase"]
    E --> F["Escalate"]
```

**Escalation decision:** Escalate.

**Documented findings:**  
The transaction sequence is consistent with card testing followed by attempted monetization. Recommend temporary card restriction, customer contact, merchant authorization review, device/IP review, and chargeback preparation if the customer confirms the transaction was unauthorized.

## Case 02: Unusual International ATM Withdrawals

**Transaction history reviewed:**  
- 2026-05-11 18:42: $84.21 grocery purchase in Ohio  
- 2026-05-12 03:08: $502.75 ATM withdrawal in Madrid  
- 2026-05-12 03:11: $502.75 ATM withdrawal in Madrid  
- 2026-05-12 03:14: $502.75 ATM withdrawal declined due to daily limit  
- Prior 12 months: no international transactions, airline purchases, hotel bookings, or travel notices  
- Prior ATM behaviour: one or two domestic withdrawals per month, usually below $120

**Review method used:**  
The review compared transaction location, travel feasibility, ATM velocity, withdrawal size, travel indicators, and prior card usage. The investigator checked whether a domestic transaction and overseas ATM withdrawals could reasonably occur within the observed timeline.

**Suspicious behaviour identified:**  
Multiple ATM withdrawals occurred overseas within hours of a domestic card-present transaction. The withdrawals were repeated in quick succession and reached the daily limit.

**Why it was considered suspicious:**  
The timeline indicates impossible or highly unlikely travel. Repeated ATM withdrawals are common when a compromised card and PIN are used to extract cash quickly. The lack of travel history or supporting travel purchases strengthens the suspicion.

**Flow chart:**  
```mermaid
flowchart TD
    A["Domestic grocery purchase"] --> B["Overseas ATM withdrawals hours later"]
    B --> C{"Travel indicators found?"}
    C -- "No" --> D["Impossible travel concern"]
    D --> E["Compromised card/PIN risk"]
    E --> F["Escalate"]
```

**Escalation decision:** Escalate.

**Documented findings:**  
Activity indicates probable card compromise. Recommend immediate card block, customer contact, fraud claim intake, ATM camera/acquirer inquiry where available, and review for possible skimming exposure.

## Case 03: New Payee Added Followed by Account Drain

**Transaction history reviewed:**  
- 2026-04-22 07:31: Online banking login from new device  
- 2026-04-22 07:38: New external payee added  
- 2026-04-22 07:46: $4,800 ACH transfer to new payee  
- 2026-04-22 07:52: $4,600 ACH transfer to same payee  
- Prior 180 days: recurring payroll deposits, rent, utilities, and no external ACH transfers  
- No previous login from the observed device or IP region

**Review method used:**  
The review examined account access events, profile changes, payee history, transfer velocity, balance impact, and historical ACH usage. The timeline was reconstructed to see whether access, payee creation, and funds movement occurred as one event chain.

**Suspicious behaviour identified:**  
A new device login was followed by new payee setup and two large ACH transfers that nearly drained the account.

**Why it was considered suspicious:**  
Account takeover commonly involves a new login source, payee addition, and rapid outbound transfers. The absence of previous external transfers makes the behaviour inconsistent with the customer's normal account use.

**Flow chart:**  
```mermaid
flowchart LR
    A["New device login"] --> B["New payee added"]
    B --> C["Large ACH transfers"]
    C --> D["Balance nearly drained"]
    D --> E["Account takeover indicators"]
    E --> F["Escalate immediately"]
```

**Escalation decision:** Escalate.

**Documented findings:**  
High-confidence account takeover indicators are present. Recommend digital banking lockout, customer verification using trusted contact details, ACH recall attempt, beneficiary review, and review of MFA events.

## Case 04: Structuring-Like Cash Deposits

**Transaction history reviewed:**  
- 2026-03-02: $9,800 cash deposit  
- 2026-03-05: $9,650 cash deposit  
- 2026-03-09: $9,900 cash deposit  
- 2026-03-13: $9,700 cash deposit  
- Prior account profile: small landscaping business with average monthly deposits of $8,000  
- Prior cash activity: irregular deposits ranging from $800 to $2,500  
- No corresponding increase in invoices, payroll, or seasonal business explanation on file

**Review method used:**  
The review compared deposit amounts, frequency, cash volume, customer business profile, expected revenue, and regulatory threshold proximity. The investigator reviewed whether the deposits were intentionally kept below a reporting threshold.

**Suspicious behaviour identified:**  
The account received repeated cash deposits just below $10,000 within a short period. The total volume far exceeded the business's historical cash deposit pattern.

**Why it was considered suspicious:**  
Repeated sub-threshold cash deposits may indicate structuring intended to avoid currency transaction reporting. The similarity of the amounts and timing suggests a pattern rather than normal business cash flow.

**Flow chart:**  
```mermaid
flowchart TD
    A["Cash deposits reviewed"] --> B["Repeated amounts near $10,000"]
    B --> C["Compare with business profile"]
    C --> D{"Expected cash volume?"}
    D -- "No" --> E["Structuring-like pattern"]
    E --> F["Escalate to AML"]
```

**Escalation decision:** Escalate.

**Documented findings:**  
Pattern warrants AML review. Recommend enhanced due diligence, source-of-funds inquiry, review of branch deposit locations, and SAR consideration by the AML team.

## Case 05: Refund Abuse Across Multiple Merchants

**Transaction history reviewed:**  
- 2026-05-01: $219.99 apparel purchase  
- 2026-05-04: $219.99 refund from same merchant  
- 2026-05-06: $318.45 electronics purchase  
- 2026-05-09: $318.45 refund from same merchant  
- 2026-05-12: $184.10 home goods purchase  
- 2026-05-15: $184.10 refund from same merchant  
- Prior 60 days: refund-to-purchase ratio of 78%  
- Prior 12 months: refund-to-purchase ratio below 15%

**Review method used:**  
The review measured refund frequency, refund timing, merchant diversity, amount matching, and change from prior refund behaviour. It also considered whether the transactions involved chargebacks, item-not-received claims, or normal return behaviour.

**Suspicious behaviour identified:**  
The customer repeatedly purchased goods and received full refunds from unrelated merchants within a few days.

**Why it was considered suspicious:**  
A high refund ratio can indicate refund manipulation, return abuse, or use of temporary credit availability. The same-dollar refunds shortly after purchase show a repeatable pattern, but the case needs more merchant-side evidence before confirming fraud.

**Escalation decision:** Monitor, with conditional escalation.

**Documented findings:**  
Behaviour is suspicious but not conclusive. Continue monitoring and escalate if refunds are linked to chargebacks, false item-not-received claims, excessive provisional credits, merchant complaints, or related accounts using the same device/address.

## Case 06: Dormant Account Reactivated for Large Transfers

**Transaction history reviewed:**  
- No customer-initiated activity from 2025-08-18 to 2026-05-20  
- 2026-05-21: Password reset  
- 2026-05-21: Contact email changed  
- 2026-05-22: $7,200 wire transfer initiated  
- 2026-05-22: $6,900 wire transfer initiated  
- Prior account use: savings account with low activity and no prior wires

**Review method used:**  
The review focused on dormancy, profile changes, credential events, new payment activity, transfer size, and whether the outgoing wires matched historical account purpose.

**Suspicious behaviour identified:**  
A dormant account was reactivated through credential and contact changes, then used for large outgoing wires.

**Why it was considered suspicious:**  
Dormant accounts are attractive takeover targets because customers may not notice activity quickly. Password reset and email change before large wires suggest the actor may have been trying to gain control and prevent alerts from reaching the true customer.

**Flow chart:**  
```mermaid
flowchart LR
    A["Dormant account"] --> B["Password reset"]
    B --> C["Email changed"]
    C --> D["Large wires initiated"]
    D --> E["High account takeover risk"]
    E --> F["Hold and escalate"]
```

**Escalation decision:** Escalate.

**Documented findings:**  
Recommend holding pending wires, verifying the customer through trusted historical contact information, reviewing login metadata, and checking whether MFA or recovery settings were changed.

## Case 07: Payroll Mule Activity

**Transaction history reviewed:**  
- 2026-04-05: $2,250 payroll deposit from unfamiliar employer  
- 2026-04-06: $2,100 P2P transfer to third party  
- 2026-04-19: $2,300 payroll deposit from second unfamiliar employer  
- 2026-04-20: $2,200 cash withdrawal  
- Prior history: student account with part-time wages averaging $480 biweekly  
- No employment profile update or direct deposit setup history for the two employers

**Review method used:**  
The review compared incoming payroll originators, deposit amounts, employment profile, speed of fund movement, and withdrawal channels. It also checked whether the funds were retained for normal living expenses or quickly moved onward.

**Suspicious behaviour identified:**  
Payroll deposits from unrelated employers were received and quickly removed through P2P transfer and cash withdrawal.

**Why it was considered suspicious:**  
Mule accounts often receive fraudulent payroll, tax, or benefit deposits and quickly move proceeds out. The account profile and historical income do not support the sudden deposit amounts or multiple employers.

**Escalation decision:** Escalate.

**Documented findings:**  
Potential mule activity. Recommend employer verification, deposit return review, account restriction, recipient review, and AML referral.

## Case 08: Elder Financial Exploitation Concern

**Transaction history reviewed:**  
- Customer age: 82  
- 2026-05-03: $3,000 cashier's check to new individual payee  
- 2026-05-08: $4,500 wire transfer to same payee  
- 2026-05-14: $2,800 cash withdrawal while accompanied by unknown person at branch  
- Prior history: predictable pension deposits, utility payments, and low discretionary spend  
- No prior wires or cashier's checks to the payee

**Review method used:**  
The review considered customer vulnerability indicators, new payee activity, branch notes, transaction size, third-party involvement, and deviation from historical banking habits.

**Suspicious behaviour identified:**  
The customer began sending funds to a new individual payee and appeared at the branch with an unknown person during a large cash withdrawal.

**Why it was considered suspicious:**  
The pattern may indicate coercion, romance scam activity, caregiver exploitation, or undue influence. The customer's age, sudden behaviour change, and third-party presence increase the risk of financial exploitation.

**Flow chart:**  
```mermaid
flowchart TD
    A["Elder customer profile"] --> B["New individual payee"]
    B --> C["Large cashier's check/wire"]
    C --> D["Unknown person present at withdrawal"]
    D --> E["Potential exploitation or coercion"]
    E --> F["Escalate to specialist protocol"]
```

**Escalation decision:** Escalate.

**Documented findings:**  
Recommend elder exploitation protocol, careful customer contact, branch follow-up, possible welfare check through approved channels, and referral to protective services if internal policy thresholds are met.

## Case 09: Friendly Fraud Chargebacks

**Transaction history reviewed:**  
- 2026-04-01: $142.60 restaurant purchase, card present  
- 2026-04-03: $96.10 rideshare charges  
- 2026-04-05: $311.49 hotel booking  
- 2026-04-09: Customer disputed all three as unauthorized  
- Prior 6 months: 14 disputes, 11 involving card-present or customer-used services  
- Transaction locations match customer's usual city and device activity

**Review method used:**  
The review compared disputed transactions against location data, card-present indicators, customer travel/activity, merchant type, dispute history, and prior provisional credit outcomes.

**Suspicious behaviour identified:**  
The customer repeatedly disputed transactions that appeared consistent with normal location and spending behaviour.

**Why it was considered suspicious:**  
Frequent disputes on plausible customer-used transactions may indicate first-party fraud or misuse of chargeback protections. The history of repeated disputes makes the new claims higher risk than an isolated complaint.

**Escalation decision:** Escalate for first-party fraud review.

**Documented findings:**  
Recommend dispute pattern review, merchant evidence collection, comparison with device/location data, and provisional credit controls consistent with policy.

## Case 10: Business Account Used for Personal Luxury Spend

**Transaction history reviewed:**  
- Business type: small medical billing service  
- 2026-05-02: $2,980 luxury boutique purchase  
- 2026-05-05: $1,850 jewelry purchase  
- 2026-05-07: $4,600 travel package  
- Normal history: payroll, software subscriptions, office rent, insurance, and professional services  
- No prior luxury retail or personal travel spend on the business account

**Review method used:**  
The review compared merchant categories against business purpose, transaction size, account ownership, historical spend, and any known authorized cardholder activity.

**Suspicious behaviour identified:**  
Business funds were used for personal luxury purchases unrelated to the stated business purpose.

**Why it was considered suspicious:**  
Personal spending from a business account can indicate internal misuse, embezzlement, commingling, or unauthorized cardholder behaviour. However, it is not automatically external fraud because owners sometimes use business accounts improperly without account compromise.

**Escalation decision:** Monitor, with business relationship review.

**Documented findings:**  
Recommend relationship manager outreach, authorized user review, and continued monitoring for employee misuse, business ownership disputes, loan covenant concerns, or chargeback claims.

## Case 11: Synthetic Identity Credit Bust-Out

**Transaction history reviewed:**  
- Account opened: 2026-01-15  
- January-March: low utilization and on-time payments  
- 2026-04-03: Credit limit increase approved  
- 2026-04-10 to 2026-04-18: $14,900 total spend across electronics, gift cards, and travel  
- 2026-05-12: Payment returned NSF  
- Credit profile: thin file with limited history and recent address changes

**Review method used:**  
The review considered account age, credit-building pattern, limit increase timing, rapid utilization, merchant risk, returned payments, and identity consistency.

**Suspicious behaviour identified:**  
A new credit account showed controlled positive behaviour, received a limit increase, then rapidly maxed out through high-risk spend before payment failure.

**Why it was considered suspicious:**  
This resembles synthetic identity or bust-out fraud. Fraudsters may build trust with small payments, obtain higher limits, purchase resale-friendly goods, and stop repayment.

**Flow chart:**  
```mermaid
flowchart LR
    A["New thin-file account"] --> B["Good early payments"]
    B --> C["Limit increase"]
    C --> D["Rapid high-risk spend"]
    D --> E["Returned payment"]
    E --> F["Bust-out risk"]
    F --> G["Escalate"]
```

**Escalation decision:** Escalate.

**Documented findings:**  
Recommend identity review, bureau and application cross-checks, merchant fulfillment hold where possible, credit line suspension, and fraud/collections coordination.

## Case 12: Repeated Gift Card Purchases After Scam-Like Calls

**Transaction history reviewed:**  
- 2026-05-18 10:06: $500 gift card purchase  
- 2026-05-18 10:22: $500 gift card purchase  
- 2026-05-18 10:41: $500 gift card purchase  
- 2026-05-18 11:03: $500 gift card purchase declined  
- Prior history: no gift card purchases over $100  
- Same merchant location used for all approved purchases

**Review method used:**  
The review examined repeated round-dollar amounts, merchant category, velocity, declined attempts, and prior gift card behaviour. The investigator treated the pattern as possible scam victimization rather than assuming the customer was the fraudster.

**Suspicious behaviour identified:**  
Multiple same-day gift card purchases occurred in identical round-dollar amounts, followed by a decline at the same value.

**Why it was considered suspicious:**  
Scam victims are often instructed to buy gift cards repeatedly and provide codes to the scammer. The velocity, amount pattern, and lack of prior gift card behaviour are strong scam indicators.

**Escalation decision:** Escalate.

**Documented findings:**  
Recommend customer contact, scam education script, temporary gift card controls, transaction decline review, and review for related wire, crypto, or P2P transfers.

## Case 13: Check Deposit Kiting Indicators

**Transaction history reviewed:**  
- 2026-04-07: $6,200 mobile check deposit from external bank  
- 2026-04-08: $5,900 debit card cash-like transactions  
- 2026-04-10: Check returned insufficient funds  
- 2026-04-14: $7,100 mobile check deposit from another external bank  
- 2026-04-15: $6,800 outgoing transfer  
- Prior history: no mobile deposits above $900

**Review method used:**  
The review compared deposit availability timing, returned items, withdrawal timing, deposit source, mobile deposit history, and whether funds were removed before clearing.

**Suspicious behaviour identified:**  
Funds from recently deposited checks were withdrawn or transferred before the checks cleared, and one check already returned unpaid.

**Why it was considered suspicious:**  
Repeated use of unavailable check funds is consistent with check kiting or deposit fraud. The customer appears to be exploiting provisional credit before the paying bank confirms funds.

**Flow chart:**  
```mermaid
flowchart TD
    A["Mobile check deposit"] --> B["Funds made available"]
    B --> C["Funds quickly spent/transferred"]
    C --> D["Check returns unpaid"]
    D --> E["Second large check deposited"]
    E --> F["Deposit fraud/kiting risk"]
    F --> G["Escalate"]
```

**Escalation decision:** Escalate.

**Documented findings:**  
Recommend mobile deposit restriction, extended holds, loss prevention referral, review of external accounts, and recovery action for returned item loss.

## Case 14: Marketplace Seller Scam

**Transaction history reviewed:**  
- 2026-05-02: $740 incoming payment from marketplace buyer  
- 2026-05-03: $735 instant transfer to external wallet  
- 2026-05-05: Buyer filed item-not-received claim  
- 2026-05-06: $680 incoming payment from second buyer  
- 2026-05-07: $675 instant transfer to external wallet  
- Account age: 26 days

**Review method used:**  
The review focused on incoming payment source, immediate withdrawals, customer account age, buyer complaints, marketplace pattern, and whether funds were retained for dispute resolution.

**Suspicious behaviour identified:**  
Marketplace buyer funds were quickly moved to an external wallet, and at least one buyer filed an item-not-received claim.

**Why it was considered suspicious:**  
This pattern suggests the account holder may be accepting payments for goods that are not shipped, then removing funds before disputes are processed. The new account age increases risk.

**Escalation decision:** Escalate.

**Documented findings:**  
Recommend account hold, marketplace complaint review, linkage analysis for repeated buyer claims, external wallet review, and recovery attempt.

## Case 15: Low-Risk Travel Pattern With Prior Notice

**Transaction history reviewed:**  
- 2026-05-01: Airline purchase to Japan  
- 2026-05-03: Hotel authorization in Tokyo  
- 2026-05-04 to 2026-05-09: Restaurants, transit, and retail in Tokyo  
- Customer submitted travel notice before departure  
- Prior annual history includes similar international travel  
- No unusual declines, high-risk cash withdrawals, or new account access changes

**Review method used:**  
The review compared geography, travel notice, supporting travel purchases, previous travel behaviour, merchant types, and transaction size.

**Suspicious behaviour identified:**  
International transactions occurred outside the customer's normal domestic region.

**Why it was not escalated as suspicious:**  
Geography alone is a weak indicator when there is a clear travel trail. Airline purchase, hotel authorization, travel notice, and prior similar travel explain the activity.

**Flow chart:**  
```mermaid
flowchart TD
    A["International transactions"] --> B{"Travel notice or supporting purchases?"}
    B -- "Yes" --> C["Compare with prior travel history"]
    C --> D{"Consistent pattern?"}
    D -- "Yes" --> E["Do not escalate"]
    D -- "No" --> F["Continue review"]
```

**Escalation decision:** Do not escalate.

**Documented findings:**  
No fraud escalation recommended. Activity aligns with declared travel and customer history. Continue standard monitoring.

## Case 16: High-Velocity P2P Transfers to Multiple New Recipients

**Transaction history reviewed:**  
- 2026-05-20 13:01: $300 P2P transfer to new recipient  
- 2026-05-20 13:06: $450 P2P transfer to second new recipient  
- 2026-05-20 13:09: $500 P2P transfer to third new recipient  
- 2026-05-20 13:15: $500 P2P transfer declined  
- Prior history: one or two P2P transfers monthly under $75  
- No prior payments to the three recipients

**Review method used:**  
The review considered recipient novelty, transfer velocity, amount increase, declined attempt, prior P2P baseline, and account access events around the transfers.

**Suspicious behaviour identified:**  
Multiple new recipients were paid within minutes, with amounts much higher than the customer's normal P2P usage.

**Why it was considered suspicious:**  
High-velocity transfers to new recipients are common in account takeover and scam cases. The declined attempt suggests the actor may have tried to continue transferring until blocked by limits.

**Escalation decision:** Escalate.

**Documented findings:**  
Recommend P2P suspension, customer verification, recipient linkage analysis, device/IP review, and recovery attempt through the P2P network where possible.

## Case 17: Merchant Descriptor Mismatch

**Transaction history reviewed:**  
- 2026-05-06: $89.99 recurring charge from "STREAM-SUPPORT247"  
- 2026-05-13: $89.99 recurring charge from same merchant  
- 2026-05-20: $89.99 recurring charge from same merchant  
- Customer normally pays $14.99 monthly for a legitimate streaming service  
- Merchant website appears unrelated to the known streaming provider  
- No clear customer authorization record available in notes

**Review method used:**  
The review compared merchant descriptor, amount, recurrence frequency, merchant website, known customer subscriptions, and prior customer authorization indicators.

**Suspicious behaviour identified:**  
The merchant descriptor resembles a legitimate streaming support service, but the amount and frequency do not match the customer's normal subscription.

**Why it was considered suspicious:**  
Deceptive merchants may use familiar-looking descriptors to avoid detection. The repeated weekly charges at a much higher amount suggest possible subscription trap, merchant abuse, or unauthorized billing.

**Escalation decision:** Escalate.

**Documented findings:**  
Recommend merchant investigation, customer contact, dispute support, recurring payment block, and review for broader merchant complaint trends.

## Case 18: Crypto Purchase After New Device Login

**Transaction history reviewed:**  
- 2026-05-23 22:17: Login from new device and new IP region  
- 2026-05-23 22:25: $3,000 debit purchase at crypto exchange  
- 2026-05-23 22:33: $2,500 debit purchase at second crypto exchange  
- 2026-05-23 22:41: $2,500 purchase declined  
- Prior history: no crypto-related transactions  
- Prior debit card average transaction: $64

**Review method used:**  
The review linked account access events to transaction events, then compared merchant category, transaction size, speed, and recovery risk against historical behaviour.

**Suspicious behaviour identified:**  
A new device login was followed by rapid, large crypto purchases and a declined additional attempt.

**Why it was considered suspicious:**  
Crypto purchases are high risk because funds are often irreversible. New device access plus immediate crypto spend is a strong account takeover or scam indicator.

**Flow chart:**  
```mermaid
flowchart LR
    A["New device/IP login"] --> B["Large crypto purchase"]
    B --> C["Second crypto purchase"]
    C --> D["Further attempt declined"]
    D --> E["High recovery risk"]
    E --> F["Escalate"]
```

**Escalation decision:** Escalate.

**Documented findings:**  
Recommend card controls, customer contact, device review, merchant authorization reversal attempt where available, and scam-victim screening.

## Case 19: Normal Seasonal Spending Increase

**Transaction history reviewed:**  
- 2026-11-25: $420 department store purchase  
- 2026-11-27: $310 electronics purchase  
- 2026-11-28: $275 toy store purchase  
- Prior years show similar holiday shopping spikes  
- No new device, new payee, unusual geography, or high-risk cash activity  
- Transactions occurred at merchants previously used by the customer

**Review method used:**  
The review compared current spend against seasonal patterns, prior-year behaviour, merchant familiarity, transaction location, and account access indicators.

**Suspicious behaviour identified:**  
Spending increased above the customer's normal monthly average.

**Why it was not escalated as suspicious:**  
The increase is explained by seasonal holiday shopping and matches prior years. No additional risk indicators were present.

**Escalation decision:** Do not escalate.

**Documented findings:**  
No suspicious fraud pattern identified. Documented as expected seasonal spending and left under standard automated monitoring.

## Case 20: Multiple Failed Login Attempts Before Transfer

**Transaction history reviewed:**  
- 2026-05-10 01:12 to 01:21: Nine failed online banking logins  
- 2026-05-10 01:24: Successful login  
- 2026-05-10 01:29: $1,950 transfer to new external account  
- 2026-05-10 01:34: $1,950 second transfer attempt declined  
- Prior history: no failed login clusters and no external transfers  
- Login time was outside the customer's normal activity window

**Review method used:**  
The review reconstructed the login sequence, compared it with transfer activity, checked recipient novelty, reviewed time-of-day behaviour, and assessed whether the failed attempts indicated credential attack.

**Suspicious behaviour identified:**  
Repeated failed login attempts were followed by successful login and a transfer to a new external account.

**Why it was considered suspicious:**  
This is consistent with credential stuffing or password guessing followed by unauthorized funds movement. The new recipient and declined second transfer increase urgency.

**Flow chart:**  
```mermaid
flowchart TD
    A["Multiple failed logins"] --> B["Successful login"]
    B --> C["New external transfer"]
    C --> D["Second transfer declined"]
    D --> E["Credential compromise indicators"]
    E --> F["Escalate"]
```

**Escalation decision:** Escalate.

**Documented findings:**  
Recommend digital lockout, password reset, MFA review, external transfer hold, customer confirmation, and review of IP/device reputation.

## Case 21: Nonprofit Account Receives Unusual Foreign Donations

**Transaction history reviewed:**  
- Organization type: local education nonprofit  
- 2026-04-02: $12,000 incoming wire from offshore company  
- 2026-04-04: $11,500 outgoing wire to unrelated consulting firm  
- 2026-04-11: $15,000 incoming wire from second offshore company  
- 2026-04-12: $14,600 outgoing wire to same consulting firm  
- Prior history: small local donations and grant payments  
- No documented relationship with the offshore companies or consulting firm

**Review method used:**  
The review compared counterparties, geography, pass-through timing, nonprofit purpose, expected donation patterns, and beneficial ownership risk.

**Suspicious behaviour identified:**  
Foreign incoming wires were quickly routed to an unrelated third party, leaving little retained value for the nonprofit.

**Why it was considered suspicious:**  
Rapid pass-through activity can indicate money laundering, misuse of nonprofit accounts, or concealment of true counterparties. The activity does not align with the stated nonprofit purpose.

**Escalation decision:** Escalate.

**Documented findings:**  
Recommend AML referral, nonprofit purpose review, donor/source verification, consulting firm due diligence, and beneficial ownership review for counterparties.

## Case 22: Card-Present Transactions in Two Distant Cities

**Transaction history reviewed:**  
- 2026-05-16 12:05: $38.20 fuel purchase in Dallas  
- 2026-05-16 12:48: $612.44 card-present retail purchase in Chicago  
- 2026-05-16 13:03: $709.10 card-present retail purchase in Chicago  
- Prior location history: customer resides and spends primarily in Texas  
- No flight, travel, or mobile wallet provisioning event observed

**Review method used:**  
The review checked transaction location, timestamp, point-of-sale entry mode, travel feasibility, prior geography, and whether digital wallet or card-present data could explain the activity.

**Suspicious behaviour identified:**  
Card-present transactions occurred in distant cities within an impossible travel window.

**Why it was considered suspicious:**  
Impossible travel strongly suggests counterfeit card use, token compromise, or a merchant/acquirer data issue. The higher-value Chicago retail purchases appear unrelated to the Dallas fuel purchase minutes earlier.

**Flow chart:**  
```mermaid
flowchart TD
    A["Dallas card-present purchase"] --> B["Chicago card-present purchases within 1 hour"]
    B --> C{"Travel possible?"}
    C -- "No" --> D["Impossible travel"]
    D --> E["Counterfeit/token compromise risk"]
    E --> F["Escalate"]
```

**Escalation decision:** Escalate.

**Documented findings:**  
Recommend card block and reissue, customer contact, POS entry mode review, chargeback preparation, and token/wallet review.

## Case 23: Loan Proceeds Immediately Transferred Out

**Transaction history reviewed:**  
- 2026-03-18: $18,000 personal loan funded  
- 2026-03-18: $8,500 wire to individual recipient  
- 2026-03-19: $7,900 wire to second individual recipient  
- 2026-03-21: $1,200 cash withdrawal  
- Customer stated loan purpose: home improvement  
- No payments to contractors, hardware stores, or home improvement merchants

**Review method used:**  
The review compared stated loan purpose, fund movement speed, recipient type, merchant categories, account balance movement, and whether proceeds were used in a way consistent with the application.

**Suspicious behaviour identified:**  
Loan proceeds were rapidly transferred to individuals rather than used for home improvement expenses.

**Why it was considered suspicious:**  
The pattern may indicate loan application fraud, scam victimization, or mule activity. The lack of home improvement spending conflicts with the stated loan purpose.

**Escalation decision:** Escalate.

**Documented findings:**  
Recommend loan fraud review, recipient verification, customer outreach, application representation review, and potential recovery action if fraud is confirmed.

## Case 24: Repeated Small Charitable Donations

**Transaction history reviewed:**  
- 2026-05-01 to 2026-05-31: Twelve donations ranging from $10 to $35  
- Charities are registered and geographically relevant to customer  
- Customer made similar donations during prior fundraising campaigns  
- No disputes, refunds, account access anomalies, or high-risk follow-on transfers  
- Total monthly donation amount remains affordable relative to normal income

**Review method used:**  
The review compared payment frequency, recipient legitimacy, amount size, prior donation history, account access events, and affordability.

**Suspicious behaviour identified:**  
Multiple payments went to several nonprofit entities in one month.

**Why it was not escalated as suspicious:**  
Frequency alone is not enough to support escalation. The amounts are low, recipients appear legitimate, and the activity matches prior charitable giving behaviour.

**Escalation decision:** Do not escalate.

**Documented findings:**  
Activity reviewed and determined consistent with expected customer behaviour. No additional action required.

## Case 25: Account Funding From Many Unrelated Individuals

**Transaction history reviewed:**  
- 2026-05-02 to 2026-05-09: 18 incoming P2P credits from 16 different senders  
- Amounts ranged from $95 to $480  
- 2026-05-10: $5,900 cash withdrawal  
- 2026-05-11: $2,200 crypto exchange purchase  
- Prior profile: recently opened personal checking account with no payroll  
- No established business purpose or marketplace profile documented

**Review method used:**  
The review assessed account age, number of unrelated senders, incoming payment velocity, outgoing cash/crypto movement, lack of payroll, and mismatch with stated personal account purpose.

**Suspicious behaviour identified:**  
Funds from many unrelated individuals were consolidated and quickly moved out through cash and crypto channels.

**Why it was considered suspicious:**  
This pattern is consistent with mule activity, scam proceeds aggregation, or unregistered money transmission. The account appears to receive funds from many parties and rapidly convert or withdraw them.

**Flow chart:**  
```mermaid
flowchart LR
    A["Many unrelated P2P credits"] --> B["Funds consolidated"]
    B --> C["Cash withdrawal"]
    B --> D["Crypto purchase"]
    C --> E["Potential mule activity"]
    D --> E
    E --> F["Escalate to Fraud/AML"]
```

**Escalation decision:** Escalate.

**Documented findings:**  
Recommend account restriction, source-of-funds review, sender complaint check, AML referral, linked-account analysis, device/address review, and review for unregistered money transmission risk.

## Summary of Escalation Decisions

| Case | Scenario | Decision | Primary Reason |
|---|---|---|---|
| 01 | Card testing before electronics purchase | Escalate | Testing pattern and high-risk purchase |
| 02 | International ATM withdrawals | Escalate | Impossible travel and cash extraction |
| 03 | New payee and account drain | Escalate | Account takeover indicators |
| 04 | Structuring-like deposits | Escalate | Repeated cash deposits near threshold |
| 05 | Refund abuse | Monitor | Suspicious but needs more evidence |
| 06 | Dormant account reactivation | Escalate | Profile changes followed by wires |
| 07 | Payroll mule activity | Escalate | Unusual deposits quickly moved out |
| 08 | Elder exploitation concern | Escalate | Vulnerable customer and new payee activity |
| 09 | Friendly fraud chargebacks | Escalate | Repeated plausible disputed activity |
| 10 | Business luxury spend | Monitor | Possible misuse but not confirmed fraud |
| 11 | Credit bust-out | Escalate | Rapid max-out after limit increase |
| 12 | Gift card scam pattern | Escalate | Repeated round-dollar gift card purchases |
| 13 | Check kiting indicators | Escalate | Funds used before checks cleared |
| 14 | Marketplace seller scam | Escalate | Buyer complaint and rapid fund removal |
| 15 | Travel pattern | Do not escalate | Travel explained by prior notice/history |
| 16 | High-velocity P2P transfers | Escalate | New recipients and rapid transfers |
| 17 | Descriptor mismatch | Escalate | Possible deceptive merchant billing |
| 18 | Crypto after new login | Escalate | New device and irreversible merchant type |
| 19 | Seasonal spending | Do not escalate | Matches prior holiday behaviour |
| 20 | Failed logins before transfer | Escalate | Credential attack indicators |
| 21 | Nonprofit pass-through wires | Escalate | AML pass-through concern |
| 22 | Distant card-present transactions | Escalate | Impossible travel |
| 23 | Loan proceeds transferred out | Escalate | Use inconsistent with loan purpose |
| 24 | Charitable donations | Do not escalate | Legitimate, low-risk pattern |
| 25 | Many P2P credits then cash/crypto | Escalate | Mule or money transmission concern |

