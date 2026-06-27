# Synthetic Fraud Investigation Cases

These synthetic cases are designed for fraud investigation practice. Each case includes a short transaction history review, suspicious behaviour, rationale, escalation decision, and documented findings.

## Case 01: Rapid Card Testing Before High-Value Purchase

**Transaction history reviewed:**  
- 2026-05-04 09:12: $1.00 online authorization at digital goods merchant  
- 2026-05-04 09:14: $1.00 online authorization at second digital merchant  
- 2026-05-04 09:17: $2.49 declined transaction at gaming platform  
- 2026-05-04 09:25: $1,248.90 approved electronics purchase  
- Prior 90 days: normal grocery, fuel, and utility spend under $150 per transaction

**Suspicious behaviour identified:** Multiple low-value online authorization attempts occurred within minutes, followed by a high-value electronics purchase that was inconsistent with prior customer behaviour.

**Why it is suspicious:** Fraudsters often use small transactions to test whether card credentials are active before attempting a larger purchase. The pattern, merchant category shift, and sudden transaction size increase create elevated fraud risk.

**Escalation decision:** Escalate.

**Documented findings:** The account shows likely card-testing activity followed by a high-risk purchase. Recommend temporary card restriction, customer contact, and review of device/IP data for the online transactions.

## Case 02: Unusual International ATM Withdrawals

**Transaction history reviewed:**  
- 2026-05-11 18:42: $84.21 grocery purchase in Ohio  
- 2026-05-12 03:08: $502.75 ATM withdrawal in Madrid  
- 2026-05-12 03:11: $502.75 ATM withdrawal in Madrid  
- 2026-05-12 03:14: $502.75 ATM withdrawal declined due to limit  
- Prior 12 months: no international transactions or travel-related purchases

**Suspicious behaviour identified:** ATM cash withdrawals occurred overseas within hours of a domestic in-person transaction.

**Why it is suspicious:** The travel timeline is unrealistic without supporting travel purchases. Repeated ATM withdrawals in rapid succession are consistent with compromised card and PIN use.

**Escalation decision:** Escalate.

**Documented findings:** Activity indicates probable card compromise. Recommend blocking card, filing fraud claim intake, and checking for possible skimming exposure.

## Case 03: New Payee Added Followed by Account Drain

**Transaction history reviewed:**  
- 2026-04-22 07:31: Online banking login from new device  
- 2026-04-22 07:38: New external payee added  
- 2026-04-22 07:46: $4,800 ACH transfer to new payee  
- 2026-04-22 07:52: $4,600 ACH transfer to same payee  
- Prior 180 days: recurring payroll deposits and bill payments only

**Suspicious behaviour identified:** New device login, new payee setup, and large transfers occurred within a short timeframe.

**Why it is suspicious:** Account takeover cases commonly involve rapid profile changes and outgoing transfers to newly added beneficiaries. The transfers nearly drained the account and were inconsistent with historical use.

**Escalation decision:** Escalate.

**Documented findings:** High-confidence account takeover indicators are present. Recommend immediate digital banking lockout, customer verification, ACH recall attempt, and beneficiary review.

## Case 04: Structuring-Like Cash Deposits

**Transaction history reviewed:**  
- 2026-03-02: $9,800 cash deposit  
- 2026-03-05: $9,650 cash deposit  
- 2026-03-09: $9,900 cash deposit  
- 2026-03-13: $9,700 cash deposit  
- Prior account profile: small landscaping business with average monthly deposits of $8,000

**Suspicious behaviour identified:** Multiple cash deposits were repeatedly made just below the $10,000 reporting threshold.

**Why it is suspicious:** Repeated sub-threshold deposits may indicate structuring intended to avoid currency transaction reporting. The volume materially exceeds expected business activity.

**Escalation decision:** Escalate.

**Documented findings:** Pattern warrants AML review. Recommend enhanced due diligence, source-of-funds inquiry, and SAR consideration by the AML team.

## Case 05: Refund Abuse Across Multiple Merchants

**Transaction history reviewed:**  
- 2026-05-01: $219.99 apparel purchase  
- 2026-05-04: $219.99 refund from same merchant  
- 2026-05-06: $318.45 electronics purchase  
- 2026-05-09: $318.45 refund from same merchant  
- 2026-05-12: $184.10 home goods purchase  
- 2026-05-15: $184.10 refund from same merchant  
- Prior 60 days: unusually high refund-to-purchase ratio of 78%

**Suspicious behaviour identified:** The customer repeatedly purchased and refunded goods across unrelated merchants.

**Why it is suspicious:** A high refund rate can indicate refund manipulation, return fraud, or use of temporary credit availability. The behaviour is repetitive and materially different from ordinary consumer patterns.

**Escalation decision:** Monitor, with conditional escalation.

**Documented findings:** Behaviour is suspicious but not conclusive without merchant dispute data. Continue monitoring and escalate if refunds are tied to chargebacks, false item-not-received claims, or linked accounts.

## Case 06: Dormant Account Reactivated for Large Transfers

**Transaction history reviewed:**  
- No customer-initiated activity from 2025-08-18 to 2026-05-20  
- 2026-05-21: Password reset  
- 2026-05-21: Contact email changed  
- 2026-05-22: $7,200 wire transfer initiated  
- 2026-05-22: $6,900 wire transfer initiated

**Suspicious behaviour identified:** A dormant account became active after credential and contact changes, then initiated large outgoing wires.

**Why it is suspicious:** Dormant accounts are common takeover targets because changes may go unnoticed. Profile changes followed by high-value wires are strong account takeover indicators.

**Escalation decision:** Escalate.

**Documented findings:** Recommend holding pending wires, verifying customer identity through trusted contact channels, and reviewing login metadata.

## Case 07: Payroll Mule Activity

**Transaction history reviewed:**  
- 2026-04-05: $2,250 payroll deposit from unfamiliar employer  
- 2026-04-06: $2,100 Zelle transfer to third party  
- 2026-04-19: $2,300 payroll deposit from second unfamiliar employer  
- 2026-04-20: $2,200 cash withdrawal  
- Prior history: student account with part-time wages averaging $480 biweekly

**Suspicious behaviour identified:** Payroll deposits from unrelated employers were quickly moved out through peer-to-peer transfer and cash withdrawal.

**Why it is suspicious:** Mule accounts often receive payroll, tax, or benefit fraud proceeds and rapidly transfer funds onward. The deposit amounts and employer changes are inconsistent with profile history.

**Escalation decision:** Escalate.

**Documented findings:** Potential mule activity. Recommend employer verification, deposit return review, account restriction, and AML referral.

## Case 08: Elder Financial Exploitation Concern

**Transaction history reviewed:**  
- Customer age: 82  
- 2026-05-03: $3,000 cashier's check to new individual payee  
- 2026-05-08: $4,500 wire transfer to same payee  
- 2026-05-14: $2,800 cash withdrawal accompanied by unknown person at branch  
- Prior history: predictable pension deposits and low monthly spend

**Suspicious behaviour identified:** New payee activity and repeated high-value withdrawals appeared after an unknown person began accompanying the customer.

**Why it is suspicious:** The pattern may indicate coercion, romance scam activity, or caregiver exploitation. The customer's age, sudden behavioural change, and third-party presence increase concern.

**Escalation decision:** Escalate.

**Documented findings:** Recommend elder exploitation protocol, branch follow-up, customer welfare check through approved channels, and possible referral to protective services depending on internal policy.

## Case 09: Friendly Fraud Chargebacks

**Transaction history reviewed:**  
- 2026-04-01: $142.60 restaurant purchase, card present  
- 2026-04-03: $96.10 rideshare charges  
- 2026-04-05: $311.49 hotel booking  
- 2026-04-09: Customer disputed all three as unauthorized  
- Prior 6 months: 14 disputes, 11 involving card-present or customer-used services

**Suspicious behaviour identified:** The customer repeatedly disputed transactions that appeared consistent with their normal location and spending behaviour.

**Why it is suspicious:** Frequent disputes on plausible transactions may indicate first-party fraud. The pattern shows possible misuse of chargeback protections.

**Escalation decision:** Escalate for first-party fraud review.

**Documented findings:** Recommend dispute pattern review, comparison with device/location data, and possible limitation of provisional credit depending on policy.

## Case 10: Business Account Used for Personal Luxury Spend

**Transaction history reviewed:**  
- Business type: small medical billing service  
- 2026-05-02: $2,980 luxury boutique purchase  
- 2026-05-05: $1,850 jewelry purchase  
- 2026-05-07: $4,600 travel package  
- Normal history: payroll, software subscriptions, office rent, insurance

**Suspicious behaviour identified:** Business funds were used for personal luxury purchases unrelated to the stated business purpose.

**Why it is suspicious:** While not automatically fraud, the spending may indicate misuse of business funds, internal fraud, or commingling that conflicts with expected account activity.

**Escalation decision:** Monitor, with business relationship review.

**Documented findings:** Recommend relationship manager outreach and continued monitoring for signs of embezzlement, loan covenant issues, or disputed business ownership.

## Case 11: Synthetic Identity Credit Bust-Out

**Transaction history reviewed:**  
- Account opened: 2026-01-15  
- January-March: low utilization and on-time payments  
- 2026-04-03: Credit limit increase approved  
- 2026-04-10 to 2026-04-18: $14,900 total spend across electronics, gift cards, and travel  
- 2026-05-12: Payment returned NSF

**Suspicious behaviour identified:** A new credit account built positive history briefly, then rapidly maxed out after a limit increase.

**Why it is suspicious:** This is consistent with synthetic identity or bust-out fraud, especially when spend shifts to high-resale-value goods and payments fail.

**Escalation decision:** Escalate.

**Documented findings:** Recommend identity review, credit bureau cross-check, merchant fulfillment hold where possible, and collections/fraud coordination.

## Case 12: Repeated Gift Card Purchases After Scam-Like Calls

**Transaction history reviewed:**  
- 2026-05-18 10:06: $500 gift card purchase  
- 2026-05-18 10:22: $500 gift card purchase  
- 2026-05-18 10:41: $500 gift card purchase  
- 2026-05-18 11:03: $500 gift card purchase declined  
- Prior history: no gift card purchases over $100

**Suspicious behaviour identified:** Multiple same-day gift card purchases occurred in round-dollar amounts.

**Why it is suspicious:** Scam victims are often instructed to buy gift cards in repeated transactions. The round amounts, velocity, and category shift indicate potential victim-assisted fraud.

**Escalation decision:** Escalate.

**Documented findings:** Recommend customer contact, scam education script, temporary purchase controls, and review for additional outgoing transfers.

## Case 13: Check Deposit Kiting Indicators

**Transaction history reviewed:**  
- 2026-04-07: $6,200 mobile check deposit from external bank  
- 2026-04-08: $5,900 debit card cash-like transactions  
- 2026-04-10: Check returned insufficient funds  
- 2026-04-14: $7,100 mobile check deposit from another external bank  
- 2026-04-15: $6,800 outgoing transfer

**Suspicious behaviour identified:** Funds from recently deposited checks were withdrawn or transferred before checks cleared.

**Why it is suspicious:** Repeated use of unavailable or returned check funds is consistent with check kiting or deposit fraud.

**Escalation decision:** Escalate.

**Documented findings:** Recommend mobile deposit restriction, funds availability review, loss prevention referral, and review of linked external accounts.

## Case 14: Marketplace Seller Scam

**Transaction history reviewed:**  
- 2026-05-02: $740 incoming payment from marketplace buyer  
- 2026-05-03: $735 instant transfer to external wallet  
- 2026-05-05: Buyer filed item-not-received claim  
- 2026-05-06: $680 incoming payment from second buyer  
- 2026-05-07: $675 instant transfer to external wallet

**Suspicious behaviour identified:** Incoming marketplace payments were rapidly transferred out, followed by buyer complaints.

**Why it is suspicious:** The pattern suggests the account holder may be collecting payments for goods not shipped and removing funds before disputes settle.

**Escalation decision:** Escalate.

**Documented findings:** Recommend account hold, marketplace claim review, linkage analysis for repeated buyer complaints, and recovery attempt.

## Case 15: Low-Risk Travel Pattern With Prior Notice

**Transaction history reviewed:**  
- 2026-05-01: Airline purchase to Japan  
- 2026-05-03: Hotel authorization in Tokyo  
- 2026-05-04 to 2026-05-09: Restaurants, transit, and retail in Tokyo  
- Customer submitted travel notice before departure  
- Prior annual history includes similar international travel

**Suspicious behaviour identified:** International transactions occurred outside the customer's normal domestic region.

**Why it is suspicious:** Geography alone is a weak indicator here because travel was expected, supported by airline/hotel purchases, and consistent with prior behaviour.

**Escalation decision:** Do not escalate.

**Documented findings:** No fraud escalation recommended. Continue standard monitoring; activity aligns with declared travel and customer history.

## Case 16: High-Velocity P2P Transfers to Multiple New Recipients

**Transaction history reviewed:**  
- 2026-05-20 13:01: $300 P2P transfer to new recipient  
- 2026-05-20 13:06: $450 P2P transfer to second new recipient  
- 2026-05-20 13:09: $500 P2P transfer to third new recipient  
- 2026-05-20 13:15: $500 P2P transfer declined  
- Prior history: one or two P2P transfers monthly under $75

**Suspicious behaviour identified:** Multiple new recipients were paid in rapid succession, with amounts much higher than historical usage.

**Why it is suspicious:** High-velocity transfers to newly added recipients are common in account takeover, scams, and mule distribution.

**Escalation decision:** Escalate.

**Documented findings:** Recommend P2P suspension, customer verification, review of device login data, and recipient linkage analysis.

## Case 17: Merchant Descriptor Mismatch

**Transaction history reviewed:**  
- 2026-05-06: $89.99 recurring charge from "STREAM-SUPPORT247"  
- 2026-05-13: $89.99 recurring charge from same merchant  
- 2026-05-20: $89.99 recurring charge from same merchant  
- Customer normally pays $14.99 monthly for legitimate streaming service  
- Merchant website appears unrelated to known streaming provider

**Suspicious behaviour identified:** Recurring charges used a descriptor resembling a legitimate service but at an unusual amount.

**Why it is suspicious:** Descriptor mimicry can be used by deceptive merchants to reduce customer detection. The amount and frequency are inconsistent with legitimate subscription history.

**Escalation decision:** Escalate.

**Documented findings:** Recommend merchant investigation, customer contact, dispute support, and possible merchant block if broader complaints exist.

## Case 18: Crypto Purchase After New Device Login

**Transaction history reviewed:**  
- 2026-05-23 22:17: Login from new device and new IP region  
- 2026-05-23 22:25: $3,000 debit purchase at crypto exchange  
- 2026-05-23 22:33: $2,500 debit purchase at second crypto exchange  
- 2026-05-23 22:41: $2,500 purchase declined  
- Prior history: no crypto-related transactions

**Suspicious behaviour identified:** New device access was followed by large crypto purchases.

**Why it is suspicious:** Crypto transactions are difficult to recover and are commonly used in account takeover and scam scenarios. The rapid activity and new device signal increase risk.

**Escalation decision:** Escalate.

**Documented findings:** Recommend card controls, customer contact, device review, and merchant authorization reversal attempt where available.

## Case 19: Normal Seasonal Spending Increase

**Transaction history reviewed:**  
- 2026-11-25: $420 department store purchase  
- 2026-11-27: $310 electronics purchase  
- 2026-11-28: $275 toy store purchase  
- Prior years show similar holiday shopping spikes  
- No new device, payee, or geography changes

**Suspicious behaviour identified:** Spending increased above the customer's monthly average.

**Why it is suspicious:** Increased spend can be a risk signal, but this pattern matches seasonal behaviour and previous years' transaction history.

**Escalation decision:** Do not escalate.

**Documented findings:** No suspicious fraud pattern identified. Documented as expected seasonal spending; continue automated monitoring.

## Case 20: Multiple Failed Login Attempts Before Transfer

**Transaction history reviewed:**  
- 2026-05-10 01:12 to 01:21: Nine failed online banking logins  
- 2026-05-10 01:24: Successful login  
- 2026-05-10 01:29: $1,950 transfer to new external account  
- 2026-05-10 01:34: $1,950 second transfer attempt declined  
- Prior history: no failed login clusters and no external transfers

**Suspicious behaviour identified:** Repeated failed login attempts preceded a successful login and new external transfer.

**Why it is suspicious:** This is consistent with credential stuffing or password guessing followed by unauthorized fund movement.

**Escalation decision:** Escalate.

**Documented findings:** Recommend digital lockout, password reset, MFA review, external transfer hold, and customer confirmation.

## Case 21: Nonprofit Account Receives Unusual Foreign Donations

**Transaction history reviewed:**  
- Organization type: local education nonprofit  
- 2026-04-02: $12,000 incoming wire from offshore company  
- 2026-04-04: $11,500 outgoing wire to unrelated consulting firm  
- 2026-04-11: $15,000 incoming wire from second offshore company  
- 2026-04-12: $14,600 outgoing wire to same consulting firm  
- Prior history: small local donations and grant payments

**Suspicious behaviour identified:** Foreign incoming wires were quickly routed to an unrelated third party.

**Why it is suspicious:** Pass-through movement can indicate money laundering, misuse of nonprofit accounts, or concealment of beneficial ownership.

**Escalation decision:** Escalate.

**Documented findings:** Recommend AML referral, nonprofit purpose review, donor/source verification, and beneficial ownership review for counterparties.

## Case 22: Card-Present Transactions in Two Distant Cities

**Transaction history reviewed:**  
- 2026-05-16 12:05: $38.20 fuel purchase in Dallas  
- 2026-05-16 12:48: $612.44 card-present retail purchase in Chicago  
- 2026-05-16 13:03: $709.10 card-present retail purchase in Chicago  
- Prior location history: customer resides and spends primarily in Texas

**Suspicious behaviour identified:** Card-present purchases occurred in distant cities within an impossible travel window.

**Why it is suspicious:** Impossible travel strongly suggests counterfeit card use, token compromise, or merchant/acquirer data issue.

**Escalation decision:** Escalate.

**Documented findings:** Recommend card block and reissue, customer contact, chargeback preparation, and review of POS entry mode.

## Case 23: Loan Proceeds Immediately Transferred Out

**Transaction history reviewed:**  
- 2026-03-18: $18,000 personal loan funded  
- 2026-03-18: $8,500 wire to individual recipient  
- 2026-03-19: $7,900 wire to second individual recipient  
- 2026-03-21: $1,200 cash withdrawal  
- Customer stated loan purpose: home improvement

**Suspicious behaviour identified:** Loan proceeds were rapidly transferred to individuals rather than used for the stated purpose.

**Why it is suspicious:** Misuse of loan proceeds may indicate application fraud, scam victimization, or mule activity. The recipient pattern is inconsistent with home improvement spending.

**Escalation decision:** Escalate.

**Documented findings:** Recommend loan fraud review, recipient verification, customer outreach, and review of application representations.

## Case 24: Repeated Small Charitable Donations

**Transaction history reviewed:**  
- 2026-05-01 to 2026-05-31: Twelve donations ranging from $10 to $35  
- Charities are registered and geographically relevant to customer  
- Customer made similar donations during prior fundraising campaigns  
- No disputes, refunds, or account access anomalies

**Suspicious behaviour identified:** Multiple payments went to several nonprofit entities in one month.

**Why it is suspicious:** Frequency alone is not enough. The amounts are low, recipients appear legitimate, and the activity matches prior customer behaviour.

**Escalation decision:** Do not escalate.

**Documented findings:** Activity reviewed and determined consistent with expected customer behaviour. No additional action required.

## Case 25: Account Funding From Many Unrelated Individuals

**Transaction history reviewed:**  
- 2026-05-02 to 2026-05-09: 18 incoming P2P credits from 16 different senders  
- Amounts ranged from $95 to $480  
- 2026-05-10: $5,900 cash withdrawal  
- 2026-05-11: $2,200 crypto exchange purchase  
- Prior profile: recently opened personal checking account with no payroll

**Suspicious behaviour identified:** Funds from many unrelated individuals were consolidated and quickly moved out through cash and crypto channels.

**Why it is suspicious:** This pattern is consistent with mule activity, scam proceeds aggregation, or unregistered money transmission.

**Escalation decision:** Escalate.

**Documented findings:** Recommend account restriction, source-of-funds review, sender complaint check, AML referral, and review for linked accounts using the same device or address.

