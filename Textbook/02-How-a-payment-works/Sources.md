---
title: "Sources for Chapter 2"
date: "2026-09-17"
status: "draft"
visibility: "public"
knowledge_as_of: "2026-09-15"
published_on: "2026-09-18"
tags: ["kind/research", "fintech-2026"]
---

[← How a payment works](README.md) · [Contents](../README.md) · [All sources and fact-checks](../../Fact-check/README.md)

> Public edition of 2026-09-18. Check dates and source limitations are preserved. Hashes in the historical audits refer to the original manuscript; public changes and current hashes are in the [edition record](../../Methodology/Edition-record.md).

# Sources for Chapter 2

v0.1 · 2026-09-15 · private · `independently_reviewed_draft` · part-02 researcher; independent reviewer: see REVIEW.md.

Fact-checking of the original edition was completed on 2026-09-17. The relationship between the original version and the public copy, the scope of adaptation and the current navigation are described in the edition record.

## How to read the source cards

Fields common to all cards: `accessed_at=2026-09-15`, timezone `Asia/Makassar`, access precision `day`; `snapshot_id=<source_id>-20260915`; `supersedes=none`; `local_path=not_saved`; `sha256=not_computed`. A snapshot ID denotes the access date, **not a saved immutable copy**. `canonical_url=url` unless a redirect is stated; `doi=not_applicable` unless one is given; `language=en` except where explicitly marked; `locale=international` except for a country scope. The author is the organization unless a personal author is named. `reviewer=part-02 researcher`, `reviewed_at=2026-09-15`; the coverage of the independent review is stated in REVIEW.md.

`full_text` means that the full text is available; `reviewed_scope` specifies the sections actually read. For long documents, no claim is made that every page was read. `updated_at=unknown`, `effective_to=unknown` unless the card states otherwise. For descriptions, research and guides, `effective_from=not_applicable`; for rules, an unknown effective date is not inferred from the publication date. Public card-scheme guides do not replace the contract/closed manuals.

Default rights: `rights=copyright retained; reading/linking only; no redistribution asserted`, `rights_basis_url=unknown`. Copies and illustrations of sources are not distributed; the chapter is our own multi-source synthesis plus synthetic examples. Saving/publishing other parties' PDFs is not part of this work. Explicitly restrictive markings and the open license of the teaching handbook are noted separately.

## P02-S001

- **CPSS/IOSCO (BIS). Principles for Financial Market Infrastructures.** [Source](https://www.bis.org/committees/cpmi/pfmi/overview).
- `source_class=standard`; `document_kind=standard overview`; published 2012-04-16, day precision; version PFMI 2012; status adopted international principles.
- `jurisdiction=international`; activity FMI settlement; audience operators/overseers. `access_status=full_text`; `access_method=direct_page`; reviewed: Principles 7–9, 12; locators **Principle 8: Settlement finality**, **Principle 12: Exchange-of-value settlement systems**.
- Independence group BIS/CPMI; interests public policy/standard setting. Limit: normative design principles, not proof that every retail rail implements them or settles in the same asset.

## P02-S002

- **Mastercard. Transaction Processing Rules.** [PDF](https://www.mastercard.com/content/dam/mccom/shared/business/support/rules-pdfs/transaction-processing-rules.pdf).
- `source_class=scheme`; `document_kind=rulebook`; version/publication **9 June 2026**, day precision; effective_from varies by provision. Public rules index warns official member rules prevail over website copies.
- `jurisdiction=global with regional exceptions`; activity authorization/clearing; `access_status=full_text`; `access_method=official_pdf`; reviewed §2.2 AVS requirements, §§2.5, 2.9 authorization excerpts, §2.15 CVC2, §2.18.1–2 clearing/disputes and regional single-message example; chapter structure checked in contents. §2.18.1 printed pp.68–69 / PDF index 67–68. Additional amount/expiry API detail is grounded in S040.
- Independence Mastercard; scheme interests. Limit: no full reading of 436 pages; no closed Dual/Single Message manuals. Contains future clauses, including TLID provision effective 2026-10-23; these are not presented as already effective. Rights footer proprietary/all rights reserved; no copy distributed.

## P02-S003

- **Mastercard. Chargebacks Made Simple Guide.** [PDF](https://www.mastercard.com/content/dam/mccom/shared/business/support/rules-pdfs/chargebacks-made-simple-guide.pdf).
- `source_class=scheme`; `document_kind=educational guide`; copyright/publication year **2025**, exact issue date unknown; not a full Chargeback Guide.
- `jurisdiction=Mastercard, exceptions apply`; `access_status=full_text`; `access_method=official_pdf`; reviewed §§1.2, 2.1–2.2, 3.1, 5.1–5.3; printed pp.3–11 / PDF pages 3–11.
- Independence Mastercard, not independent of S002. Limit: simplifies message systems and chargeback process; no blanket deadlines inferred. Rights marked **Proprietary and Confidential** in publicly linked PDF; cite/paraphrase minimally, no file/illustration redistribution.

## P02-S004

- **Stripe. Place a hold on a payment method.** [Documentation](https://docs.stripe.com/payments/place-a-hold-on-a-payment-method).
- `source_class=vendor`; `document_kind=API guide`; published/updated unknown; rolling documentation, API version not pinned.
- `jurisdiction=Stripe-supported markets/products`; `access_status=full_text`; `access_method=direct_page`; reviewed **Authorization validity windows**, **Payment method limitations**, **Capture the funds**, **Cancel the authorization**.
- Independence Stripe; commercial interest. Limit: `capture_before`, partial/multicapture behaviour are provider-specific; private-preview automatic delayed capture not treated as GA. No claim that all authorizations last seven days.

## P02-S005

- **Adyen. Capture.** [Documentation](https://docs.adyen.com/online-payments/capture).
- `source_class=vendor`; `document_kind=API guide`; dates unknown; rolling docs.
- `jurisdiction=Adyen online payments`; `access_status=full_text`; `access_method=direct_page`; reviewed **Manual capture**, response, CAPTURE/CAPTURE_FAILED, failed-capture interpretation.
- Independence Adyen; commercial. Limit: successful request and notification semantics do not establish merchant bank payout. Product-guide prose simplifies money movement; chapter separates these events explicitly.

## P02-S006

- **Bank of England. Payment and settlement.** [Source](https://www.bankofengland.co.uk/payments/payment-settlement).
- `source_class=regulator`; `document_kind=system description`; dates unknown; current page as read.
- `jurisdiction=UK sterling`; `access_status=full_text`; `access_method=direct_page`; reviewed **Faster Payments Service**, **How does net settlement work?**, **Prefunded net settlement**, gross settlement.
- Independence Bank of England. Limit: three FPS settlement cycles per business day are time-sensitive; customer processing is outside RTGS. Future changes in operating hours are not inferred to be live.

## P02-S007

- **Federal Reserve Financial Services. FedNow Service Product Sheet.** [PDF](https://www.frbservices.org/binaries/content/assets/crsocms/financial-services/fednow/fednow-product-sheet.pdf).
- `source_class=scheme`; `document_kind=operator product sheet`; exact publication unknown; historical pre-launch brochure: p.1 announces debut in 2023, p.2 lists launch features. Not a source for the edition in force in 2026; replaced by S042 for the current mechanism.
- `jurisdiction=USA FedNow`; `access_status=full_text`; `access_method=official_pdf`; reviewed pp.1–3, **Settlement in FI’s master account**, **Liquidity management transfers**, exception/nonvalue messages.
- Independence Federal Reserve. Interests operator explanation; limit: no contractual/legal completeness, no assumption of end-customer or every-bank access; final settlement and return request distinguished.

## P02-S008

- **Olivia Maciel, Nacha. A Second Chance: Understanding ACH Reversals.** [Article](https://www.nacha.org/news/second-chance-understanding-ach-reversals).
- `source_class=scheme`; `document_kind=operator educational article`; published **2026-08-06**, day precision.
- `jurisdiction=USA ACH`; `access_status=full_text`; `access_method=direct_page`; reviewed whole short article; locators **A reversal versus a return**, **What reversals cannot be used for**, **Timing matters**, **No funds available**.
- Independence Nacha. Limit: not full Nacha Operating Rules; article expressly limits errors, excludes IAT reversal, and differentiates scam recovery from error correction.

## P02-S009

- **European Payments Council. SCT Inst rulebook and implementation guidelines landing page.** [Source](https://www.europeanpaymentscouncil.eu/what-we-do/epc-payment-schemes/sepa-instant-credit-transfer/sepa-instant-credit-transfer-rulebook).
- `source_class=scheme`; `document_kind=current rulebook summary`; version **2025 SCT Inst v1.1**; stated publication/replacement **2025-10-05**; effective coverage stated until **2027-11-21 03:30 CET**. Future address-format deadline **2026-11-15**.
- `jurisdiction=SEPA EUR SCT Inst`; `access_status=full_text`; `access_method=direct_page`; reviewed whole short page, especially **Rulebook currently in effect**, ten-second timeline and regulatory changes. Referenced v1.0 PDF not used as current rulebook.
- Independence EPC. Limit: summary read, complete v1.1 rulebook not read; exact recall eligibility/deadlines therefore not reproduced.

## P02-S010

- **European Payments Council. SEPA Direct Debit.** [Source](https://www.europeanpaymentscouncil.eu/what-we-do/sepa-direct-debit).
- `source_class=scheme`; `document_kind=scheme overview`; dates/version unknown, live page.
- `jurisdiction=SEPA EUR, Core versus B2B`; `access_status=full_text`; `access_method=direct_page`; reviewed **A different scheme for consumers and businesses**, **Main differences**, mandate and **R-transactions**.
- Independence EPC, same group as S009. Limit: Core eight-week and unauthorized 13-month regimes do not apply indiscriminately to B2B or credit transfers; legal characterization requires current rulebook/statute.

## P02-S011

- **Swift. What is Swift?** [Source](https://www.swift.com/about-us/who-we-are/what-swift).
- `source_class=vendor`; `document_kind=network explanation`; dates/version unknown.
- `jurisdiction=international`; `access_status=full_text`; `access_method=direct_page`; reviewed **How does Swift work?**, paragraph beginning “In simple terms, when a customer makes an international payment…”.
- Independence Swift; infrastructure operator interests. Limit: simplified example; not a service-level guarantee or proof of beneficiary credit.

## P02-S012

- **ISO 20022 Registration Authority. Catalogue of messages.** [Catalogue](https://www.iso20022.org/catalogue-messages).
- `source_class=standard`; `document_kind=catalogue explanation`; dates/version unknown.
- `jurisdiction=international`; `access_status=full_text`; `access_method=direct_page`; reviewed **Which documents can I download from the catalogue of messages?** — MDR, MUG, schemas and optional examples.
- Independence ISO20022 RA; limit: catalogue availability does not mean all message XSDs/specifications were read. Actual family/name entries additionally checked in S039.

## P02-S013

- **Federal Reserve Financial Services. Fedwire ISO 20022 Format Frequently Asked Questions.** [FAQ](https://www.frbservices.org/resources/financial-services/wires/faq/iso-20022/format).
- `source_class=scheme`; `document_kind=implementation FAQ`; dates/version unknown, post-July-2025 migration page.
- `jurisdiction=USA Fedwire`; `access_status=full_text`; `access_method=direct_page`; reviewed FAQ **How do we handle… PDNG?**, **return of funds**, **UETR**, duplicate IMAD; PDNG → ACSC/RJCT explicitly given.
- Independence Federal Reserve, shared with S007. Limit: meanings and obligations scoped to Fedwire profile; message acceptance not generalized to beneficiary fulfillment.

## P02-S014

- **Open Banking Implementation Entity / OpenBankingUK. Domestic Payments Consents.** [Versioned page](https://openbankinguk.github.io/read-write-api-site2/standards/v3.1.3/resources-and-data-models/pisp/domestic-payment-consents/).
- `source_class=standard`; `document_kind=API profile`; **page heading v3.1.2, URL v3.1.3**, discrepancy retained; publication unknown; historical example, not asserted latest.
- `jurisdiction=UK profile`; `access_status=full_text`; `access_method=direct_page`; reviewed **Overview**, **Status**, **State Model / Payment Order Consent**.
- Independence OpenBankingUK. Limit: `Consumed` is consent state, not settlement status; no claim this profile governs all current UK banks. Exact repository commit not obtained.

## P02-S015

- **OpenID Foundation FAPI Working Group. FAPI 2.0 Security Profile.** [Specification](https://openid.net/specs/fapi-security-profile-2_0-final.html).
- `source_class=standard`; `document_kind=security profile`; version **2.0 Final**, publication **22 February 2025** (front matter, re-read on 2026-09-17; `P02-S015-20260917`); final approval independently surfaced on publisher page 2025-02-19; profile not a jurisdictional law.
- `jurisdiction=general purpose OAuth`; `access_status=full_text`; `access_method=direct_page`; reviewed **§1 Scope**, **§5 Security profile**, §5.2.2 server endpoints and metadata.
- Independence OpenID Foundation. Limit: no full implementation audit or inference that an Open Banking deployment already uses FAPI2; exact commit not captured.

## P02-S016

- **Payment Systems Regulator. APP fraud reimbursement protections.** [Source](https://www.psr.org.uk/information-for-consumers/app-fraud-reimbursement-protections/).
- `source_class=regulator`; `document_kind=consumer guidance`; dates unknown; relevant policy `effective_from=2024-10-07`; maximum **GBP 85,000** per eligible claim.
- `jurisdiction=UK eligible domestic FPS/CHAPS APP payments`; `access_status=full_text`; `access_method=direct_page`; reviewed protections, eligible persons, civil disputes and exclusions.
- Independence PSR. Limit: FAQ/policy summary does not prove eligibility of a particular claim; card purchases and other countries not covered by this inference.

## P02-S017

- **Visa. Credit Card Processing Fees & Interchange Rates.** [Source](https://usa.visa.com/support/small-business/regulations-fees.html).
- `source_class=scheme`; `document_kind=merchant explainer`; dates/version unknown.
- `jurisdiction=Visa USA context`; `access_status=full_text`; `access_method=direct_page`; reviewed definition of **interchange reimbursement fees** and **merchant discount**.
- Independence Visa. Limit: chapter does not reproduce US rate schedules or give current pricing advice; numeric rate decompositions are synthetic.

## P02-S018

- **Adyen. Invoice reconciliation guide.** [Documentation](https://docs.adyen.com/reporting/invoice-reconciliation).
- `source_class=vendor`; `document_kind=reporting guide`; dates/version unknown.
- `jurisdiction=Adyen merchant reporting`; `access_status=full_text`; `access_method=direct_page`; reviewed **Payment method fees**, interchange/scheme fees/markup, report and invoice matching.
- Independence Adyen, shared with S005/S023/S040. Commercial interests. Limit: does not prove other providers expose equivalent granularity or that IC++ is always cheaper.

## P02-S019

- **EMVCo. EMV 3-D Secure.** [Overview](https://www.emvco.com/emv-technologies/3-d-secure/).
- `source_class=standard`; `document_kind=technology overview`; dates unknown; references several specification versions, no single version inferred.
- `jurisdiction=EMV ecosystem`; `access_status=full_text`; `access_method=direct_page`; reviewed overview and links to specification/whitepaper. Detailed flow statements supported additionally by S037/S041.
- Independence EMVCo; standards-owner interest. Limit: marketing language about effectiveness is not used as empirical proof.

## P02-S020

- **Stripe. Authenticate with 3D Secure.** [Documentation](https://docs.stripe.com/payments/3d-secure/authentication-flow).
- `source_class=vendor`; `document_kind=integration guide`; dates/version unknown.
- `jurisdiction=Stripe card payment routes`; `access_status=full_text`; `access_method=direct_page`; reviewed **Disputes and liability shift**, including successful authentication, errors, exceptions and post-authorization downgrades.
- Independence Stripe, same as S004/S033/S036. Limit: “typically” retained; no global guarantee, no protection from non-fraud disputes inferred.

## P02-S021

- **Yann-Aël Le Borgne, Wissam Siblini, Bertrand Lebichot, Gianluca Bontempi. Reproducible Machine Learning for Credit Card Fraud Detection — Practical Handbook.** Publisher Université Libre de Bruxelles; author collaboration with Worldline. [Validation strategies](https://fraud-detection-handbook.github.io/fraud-detection-handbook/Chapter_5_ModelValidationAndSelection/ValidationStrategies.html); [Foreword/authors/license](https://fraud-detection-handbook.github.io/fraud-detection-handbook/Foreword.html).
- `source_class=research`; `document_kind=reproducible academic handbook`; citation year **2022**, exact release/commit unknown; not claimed journal peer-reviewed.
- `jurisdiction=methodological`; `access_status=full_text`; `access_method=direct_page`; reviewed §2 introduction, temporal training/delay/test scheme, hold-out validation and author/licence metadata; code examples not executed.
- Independence ULB/Worldline research collaboration; industry participation disclosed. `rights=prose/pictures CC BY-SA 4.0; code GPL v3`; rights_basis_url Foreword. Limit: demonstrated/simulated setting, not evaluation of a deployed merchant risk engine.

## P02-S022

- **European Banking Authority / European Central Bank. 2025 report on payment fraud.** [PDF](https://www.ecb.europa.eu/press/intro/publications/pdf/ecb.ebaecb202512.en.pdf).
- `source_class=regulator`; `document_kind=empirical report`; publication **December 2025**, publisher announcement 2025-12-15; data **H1 2022–H2 2024**.
- `jurisdiction=EU/EEA reporting PSPs`; `access_status=full_text`; `access_method=official_pdf`; web follow-up intermittently errored, original PDF successfully read directly with in-memory text extraction. Reviewed **Executive Summary pp.6–7**, §4 text/exemptions pp.27–32; no claim of reading every page or visually auditing every chart.
- Independence EBA/ECB; public-policy interpretation. Limit: observational supervisory data, different transaction composition, no causal estimate for forcing 3DS on an individual merchant. Counterpart location and issuer perspective matter.

## P02-S023

- **Adyen. Raw responses.** [Documentation](https://docs.adyen.com/development-resources/raw-acquirer-responses).
- `source_class=vendor`; `document_kind=response mapping`; dates/version unknown.
- `jurisdiction=Adyen online acquiring, network-specific`; `access_status=full_text`; `access_method=direct_page`; reviewed intro, response mapping, **Visa and Mastercard raw responses**, especially 05/51/65/1A and raw versus normalized responses.
- Independence Adyen. Limit: schemes/issuers may change codes/text; a normalized refusal is not a complete issuer explanation. Synthetic trace is not an actual declined customer payment.

## P02-S024

- **Worldpay / Global Payments. ISO 8583 Reference Guide V2.63.** [PDF](https://docs.worldpay.com/assets/pdf/Worldpay_ISO_8583_Reference_Guide_V2.63.pdf).
- `source_class=vendor`; `document_kind=processor technical profile`; version **V2.63, March 2026**, month precision; copyright Global Payments 2026 despite Worldpay URL/title.
- `jurisdiction=specified Worldpay interfaces/products`; `access_status=full_text`; `access_method=official_pdf`; reviewed **§1.2 pp.6–7**, Chapter 5 field definitions **DE2 p.236, DE4 p.241, DE11 p.248, DE18 p.255, DE37 p.276, DE38 p.277, DE39 pp.278–280, DE49 p.302, DE55 p.310**. Printed page = PDF index minus 41 in this section; direct in-memory extraction used because web find intermittently failed.
- Independence Worldpay/Global Payments; vendor profile, not ISO original or universal network format. Rights expressly proprietary/confidential, no reproduction licence claimed; no local copy/illustrations distributed. Limit: closed scheme specifications not accessed. RRN format details not generalized; visible revision/field-table differences advise checking implementation profile.

## P02-S025

- **Google. Google Pay API Web — Request objects.** [Reference](https://developers.google.com/pay/api/web/reference/request-objects).
- `source_class=vendor`; `document_kind=API reference`; rolling docs, API request examples v2, exact page update unknown.
- `jurisdiction=supported Google Pay Web markets/integrations`; `access_status=full_text`; `access_method=direct_page`; reviewed **CardParameters.allowedAuthMethods**, `PAN_ONLY`, `CRYPTOGRAM_3DS`, gateway/direct tokenization configuration.
- Independence Google. Limit: product/card-network support varies; not all cards/network-token modes supported everywhere; cryptogram label does not prove interactive EMV 3DS challenge.

## P02-S026

- **Apple. Platform Security — Paying with cards using Apple Pay.** [Document](https://support.apple.com/en-ca/guide/security/secfbd5c0e54/web).
- `source_class=vendor`; `document_kind=security guide`; exact publication/update unknown; locale en-CA, underlying technology scope broader.
- `jurisdiction=Apple Pay-supported configurations`; `access_status=full_text`; `access_method=direct_page`; reviewed payment authentication, **Device Account Number and unique security code**, device handoff distinction.
- Independence Apple; vendor security explanation. Limit: not proof that every transaction has the same liability outcome or that merchant PCI scope is zero.

## P02-S027

- **Google. Payment data cryptography for merchants.** [Documentation](https://developers.google.com/pay/api/web/guides/resources/payment-data-cryptography).
- `source_class=vendor`; `document_kind=cryptography/integration guide`; protocol **ECv2**; dates/commit unknown.
- `jurisdiction=Google Pay merchant direct integration`; `access_status=full_text`; `access_method=direct_page`; reviewed opening scope, **PaymentMethodToken** with PAN or device PAN/cryptograms, verification/decryption order and PCI statement.
- Independence Google, shared with S025. Limit: merchant guide explicitly not PSP integration guide; no custom cryptographic implementation built/tested.

## P02-S028

- **PCI Security Standards Council. FAQ 1326 — applicability to EMV Payment Tokens.** [FAQ](https://www.pcisecuritystandards.org/faqs/1326/).
- `source_class=standard`; `document_kind=FAQ`; published_at=2015-05, precision month (page: May 2015); update unknown. Re-read on 2026-09-17, access P02-S028-20260917; the access date is not the FAQ date.
- `jurisdiction=PCI/EMV token environments`; `access_status=full_text`; `access_method=direct_page`; reviewed **Payment Tokens**, TSP environment and **For all other entities (including merchants and acquirers)**.
- Independence PCI SSC. Limit: exact token definition, sufficient domain controls, connected systems and PAN presence affect scope; no general PCI compliance attestation given.

## P02-S029

- **Bank Indonesia. Quick Response Code Indonesian Standard (QRIS).** [Indonesian original](https://www.bi.go.id/id/fungsi-utama/sistem-pembayaran/ritel/kanal-layanan/QRIS/default.aspx).
- `source_class=regulator`; `document_kind=scheme overview/tariff`; `language=id`; dates/version/effective_from unknown for page; current values as read **2026-09-15**.
- `jurisdiction=Indonesia QRIS`; `access_status=full_text`; `access_method=direct_page`; reviewed **Para Pihak dalam Pemrosesan Transaksi QRIS**, MPM/CPM/static/dynamic, **Skema Tarif QRIS**, merchant onboarding; MDR UKE/UME/UBE 0.7%, separate UMI bands.
- Independence BI. English counterpart intermittently unavailable, not used as sole support. Limit: public page does not establish a foreign PSP licence, specific merchant category, settlement SLA, full cross-border coverage or chargeback process. Benefits/promotional claims not taken as measured results.

## P02-S030

- **Consumer Financial Protection Bureau. Buy Now, Pay Later: Market trends and consumer impacts.** [PDF](https://files.consumerfinance.gov/f/documents/cfpb_buy-now-pay-later-market-trends-consumer-impacts_report_2022-09.pdf).
- `source_class=regulator`; `document_kind=market research report`; published **September 2022**, month precision; survey/market data generally 2019–2021.
- `jurisdiction=USA pay-in-four study definition`; `access_status=full_text`; `access_method=official_pdf`; reviewed **§2.1 Product Definition p.6**, **§3.2 Underwriting** and executive consumer-risk discussion.
- Independence CFPB. Limit: historic product/mechanism research, not current law or worldwide BNPL definition; no 2022 legal characterization assumed current in 2026.

## P02-S031

- **Klarna. Refund an order.** [Documentation](https://docs.klarna.com/acquirer/klarna/after-payments/order-management/manage-orders-with-the-api/refund-orders-and-manage-authorizations/).
- `source_class=vendor`; `document_kind=API guide`; rolling docs; dates/commit unknown.
- `jurisdiction=specified Klarna acquirer integration`; `access_status=full_text`; `access_method=direct_page`; reviewed full/partial refund operations, **Success response: 201 Created, refund_id, location**, authorization-management distinctions.
- Independence Klarna; commercial interest. Limit: accepted refund API call is not proof of all borrower credits or merchant settlement; actual fees/payment allocation require product contract.

## P02-S032

- **Reddit user Consistent-Virus-959. Why a valid pain.001 file can still be rejected by banks.** [Permalink](https://www.reddit.com/r/fintechdev/comments/1tfi95l/why_a_valid_pain001_file_can_still_be_rejected_by/).
- `source_class=social`; `document_kind=practitioner explanation`; displayed date **“4mo ago”**, exact day unknown, `date_precision=relative`; publisher Reddit r/fintechdev.
- `jurisdiction=author examples of bank implementation profiles`; `access_status=full_text`; `access_method=direct_page`; reviewed main post intro and layered validation explanation; comments not used as factual evidence.
- Independence self-published account, identity/experience unverified. Interests: at the end of the post the author openly promotes a pain.001 validator/explainer that the author is developing; the self-promotion of the project is confirmed, commercial terms were not checked. Closing paragraphs re-read on 2026-09-17: `P02-S032-20260917`. Selection bias remains. Limit: not an authenticated incident record; no claims about named bank fault or prevalence adopted. No X case added because Reddit example already supplies the relevant question.

## P02-S033

- **Stripe. Refund and cancel payments.** [Documentation](https://docs.stripe.com/refunds).
- `source_class=vendor`; `document_kind=refund operations guide`; dates/version unknown.
- `jurisdiction=Stripe-supported methods`; `access_status=full_text`; `access_method=direct_page`; reviewed **Pending refunds**, **Failed refunds**, cancellation, tracing/reference availability.
- Independence Stripe. Limit: method-specific reference and timing availability; no promised universal return date, no production refund performed.

## P02-S034

- **Visa. Beyond the Acquirer: Additional Visa Acceptance Entities.** [PDF](https://usa.visa.com/dam/VCOM/global/support-legal/documents/visa-acceptance-entities.pdf).
- `source_class=scheme`; `document_kind=role overview`; published **2024-02-15**, day precision.
- `jurisdiction=Visa ecosystem, detailed regional rules separate`; `access_status=full_text`; `access_method=official_pdf`; reviewed **Backdrop/Merchant p.2**, **Payment Facilitator p.3**, **Third Party Agents / Independent Sales Organization p.7**.
- Independence Visa, shared with S017. Limit: public role guide not current complete rules; quantitative merchant thresholds not reused. A single entity may have multiple roles; function determines obligations.

## P02-S035

- **Bank for International Settlements. Annual Economic Report 2025, Chapter III: The next-generation monetary and financial system.** [Chapter](https://www.bis.org/publications/aer-2025/next-generation-monetary-financial-system).
- `source_class=regulator`; `document_kind=analytical report`; publication **2025**, year precision in this card; forward-looking proposals separated from existing mechanics.
- `jurisdiction=international banking`; `access_status=full_text`; `access_method=direct_page`; reviewed correspondent banking description, nostro/vostro and cross-border example; proposals on tokenized infrastructure not used as deployed outcome.
- Independence BIS, shared with S001. Limit: authoritative explanation with policy perspective, not a specific corridor agreement or FX quote.

## P02-S036

- **Stripe. How disputes work.** [Documentation](https://docs.stripe.com/disputes/how-disputes-work).
- `source_class=vendor`; `document_kind=operations guide`; dates/version unknown.
- `jurisdiction=Stripe card disputes`; `access_status=full_text`; `access_method=direct_page`; reviewed **Receive a dispute**, **Dispute fees**, **Dispute withdrawals** and amount-return flow.
- Independence Stripe. Limit: varies by location/network/contract; chapter fee amounts synthetic, provider's non-refundable-fee rule not generalized to all PSPs.

## P02-S037

- **EMVCo. EMV 3-D Secure Whitepaper V2 — Challenge Flow, Business Overview.** [Section](https://www.emvco.com/dynamic/emv-3-d-secure-whitepaper-v2/challenge-flow/business-overview/).
- `source_class=standard`; `document_kind=technical whitepaper overview`; version Whitepaper **V2**, exact date unknown; references 3DS2 versions separately.
- `jurisdiction=EMV 3DS`; `access_status=full_text`; `access_method=direct_page`; reviewed short **Business Overview**, ACS-driven challenge and OTP/OOB examples.
- Independence EMVCo. Limit: claims of improved fraud/conversion on this page are promotional/general, not empirical evidence used by chapter.

## P02-S038

- **European Commission / EUR-Lex. Delegated Regulation (EU) 2018/389, SCA and secure communication.** [Original record](https://eur-lex.europa.eu/legal-content/EN/ALL/?uri=CELEX:32018R0389); [attempted consolidation](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02018R0389-20230725).
- `source_class=law`; `document_kind=delegated regulation`; signed **2017-11-27** from official index; precise consolidated current-effective status **not established in this run**.
- `jurisdiction=EU/EEA payment services scope`; `access_status=blocked`; `access_method=direct_page attempted, search_index metadata`; reviewed_scope **metadata/snippets only**, not legislation text. Web returned three-line challenge; direct PDF attempt returned HTTP 202 HTML.
- Independence EU legislature. **Not used as evidence for exact thresholds or legal operational conclusions.** Gap: reread authoritative current consolidated articles on exemptions, thresholds, effective dates before legal table or implementation.

## P02-S039

- **ISO 20022 Registration Authority. ISO 20022 Message Definitions — Payments domain.** [Catalogue of entries](https://www.iso20022.org/iso-20022-message-definitions?business-domain%5B0%5D=1).
- `source_class=standard`; `document_kind=message catalogue`; inspected sets updated **2026-03-19**; entries include `pain.001.001.13` and `camt.053.001.14`.
- `jurisdiction=international definitions`; `access_status=full_text`; `access_method=direct_page`; reviewed **Payments Initiation**, **Bank-to-Customer Cash Management**, names and version IDs. XSDs not downloaded/read.
- Independence ISO20022 RA, same as S012. Limit: latest catalogue version does not imply banks migrated to it; enough for message-purpose names, not schema-validation claims.

## P02-S040

- **Adyen. Pre-authorisation and authorisation adjustment.** [Documentation](https://docs.adyen.com/online-payments/classic-integrations/modify-payments/adjust-authorisation).
- `source_class=vendor`; `document_kind=classic integration guide`; dates/version unknown.
- `jurisdiction=eligible Adyen methods/MCCs`; `access_status=full_text`; `access_method=direct_page`; reviewed **Adjust the pre-authorisation amount**, **Extend the authorisation**, **Finalize**, availability/expiry caveats.
- Independence Adyen. Limit: extension failure may terminate original authorization for specified networks; cannot generalize “all failed increments preserve hold.” Classic API not recommended as current integration default.

## P02-S041

- **EMVCo. EMV 3-D Secure Whitepaper V2 — Improving Risk Analysis and Frictionless Flow, Business Overview.** [Section](https://www.emvco.com/dynamic/emv-3-d-secure-whitepaper-v2/improving-risk-emv-3-d-secure-whitepaper-v2-analysis-and-frictionless-flow/business-overview/).
- `source_class=standard`; `document_kind=whitepaper section`; version Whitepaper **V2**, publication/update unknown.
- `jurisdiction=EMV 3DS`; `access_status=full_text`; `access_method=direct_page`; reviewed short business overview: transaction/context data and authentication without additional cardholder interaction.
- Independence EMVCo, same as S019/S037. Limit: standards/mechanism explanation, not independent efficacy estimate. Initial guessed shorter path returned unavailable; actual publisher navigation path above verified.

## General open questions

- There are no permitted real customer/production traces for decline/capture; all traces in the chapter are synthetic.
- Closed ISO/scheme technical manuals were not obtained; wire-compatible serialization and certification are not claimed.
- The complete current rulebooks of all bank schemes, detailed QRIS returns and the merchant settlement SLA were not read; the scope of the conclusions is limited to the explicitly cited pages.
- The exact 2026 legal SCA-exemption thresholds remain unconfirmed from a readable text of the rule; S038 is a blocked candidate.
- There is no confirmed specific BNPL/crypto-in combination; no provider support, authorized activity or executed payment is claimed.

## P02-S042

- **Federal Reserve Banks. Operating Circular No.8 — Funds Transfers Through the FedNow Service.** [Official PDF](https://www.frbservices.org/binaries/content/assets/crsocms/resources/rules-regulations/040126-operating-circular-8.pdf).
- source_class=scheme; document_kind=operating circular; effective_from=2026-04-01; §23.1 supersedes edition 2026-01-05. Publication date unknown. USA, FedNow participants.
- snapshot_id=P02-S042-20260917; accessed_at=2026-09-17 Asia/Makassar; access_status=partial_text; access_method=official_pdf. Read §§1,2.25,2.39,7.1,9.1.16,9.2–9.8,11,23.1; not all 44 pages.
- Scope: settlements, returns, messages and uncertain outcomes. The complete set of Regulation J/OC1/OC5 was not checked. Independence=FederalReserve; rights and absence of a saved copy as in the common fields.

## P02-S043 — Federal Reserve, Commercial Bank Examination Manual: International—Glossary

- Author/publisher: Board of Governors of the Federal Reserve System; source_class=regulator; document_kind=supervisory_manual_glossary; language=EN.
- [Official PDF](https://www.federalreserve.gov/boarddocs/supmanual/cbem/7000.pdf), §7010.1 International—Glossary, Vostro account entry, PDFpage30 (1-based). The compilation includes sections with different dates; its overall publication/update date is not established from this excerpt. Not presented as a newly effective legal rule.
- snapshot_id=P02-S043-20260917-deep; accessed_at=2026-09-17 Asia/Makassar; access_status=partial_text; access_method=official_pdf. Root read the Vostro account entry and §7000.0 introductory cross-reference to due-from foreign bank demand/nostro accounts. Full140-page compilation not reviewed.
- Scope: correspondent account terminology, reciprocal nostro/vostro perspectives. No actual bank balance, currency route, fee or current regulatory permission established. Introduced to complete the definition evidence for C018; S035 remains the correspondent-banking mechanism source.
- local_path=not_saved; hash=not_recorded. Limited original synthesis with attribution; no full PDF distribution. Independent recheck and exact scope are in SOURCE_AUDIT.md, not implied by this editorial access note.

## Sources added after the knowledge cutoff

Cards appended by the weekly [timeline](../../Timeline/README.md). They follow the same fields as the cards above; numbering continues.

### P02-S044 — EPC153-22 v2.2: Guidance Document — Provision of Addresses under the EPC Payment Schemes

- **URL:** [EPC PDF](https://www.europeanpaymentscouncil.eu/sites/default/files/kb/file/2026-09/EPC153-22%20v2.2%20EPC%20guidance%20document%20-%20Provision%20of%20Addresses%20under%20the%20EPC%20Payment%20Schemes.pdf).
- **source_class / document_kind:** `scheme` / guidance document; **publisher:** European Payments Council.
- **published_at:** 2026-09-30; **effective_from:** 2026-09-30.
- **jurisdiction / scope:** SEPA; all five EPC payment schemes; address formats.
- **snapshot_id:** `P02-S044-20261022`; **accessed_at:** 2026-10-22 Asia/Makassar; **access:** partial_text (pp. 1–2), official_pdf.
- **reviewed_scope:** Cover and the "important message" on the end date for unstructured addresses.
- **limitations:** The table of contents still shows the old "15 November 2026" section headings, while the body text now refers to "a future still to be set end date" (full PDF checked during verification, 2026-10-22); only the end date was changed. The decision was taken at the September 2026 meeting of the Payment Scheme Management Board; the exact day is not stated. Added by the weekly timeline, [Week 40](../../Timeline/2026-W40.md).

### P02-S045 — EPC131-17 v4.1: Clarification Paper on the SCT and SCT Inst Scheme Rulebooks

- **URL:** [EPC PDF](https://www.europeanpaymentscouncil.eu/sites/default/files/kb/file/2026-09/EPC131-17%20v4.1%20Clarification%20Paper%20SCT%20and%20SCT%20Inst%20scheme%20rulebooks.pdf).
- **source_class / document_kind:** `scheme` / clarification paper; **publisher:** European Payments Council.
- **published_at:** 2026-09-30; **effective_from:** not_applicable.
- **jurisdiction / scope:** SEPA; SCT and SCT Inst.
- **snapshot_id:** `P02-S045-20261022`; **accessed_at:** 2026-10-22 Asia/Makassar; **access:** partial_text (pp. 1–2), official_pdf.
- **reviewed_scope:** Cover and the "important message" on unstructured addresses.
- **limitations:** Does not set a new end date. Added by the weekly timeline, [Week 40](../../Timeline/2026-W40.md).

### P02-S046 — Payments Canada: Canada launches the Real-Time Rail, bringing 24/7 payment infrastructure to the national economy

- **URL:** [Payments Canada launch announcement](https://www.payments.ca/canada-launches-real-time-rail-bringing-247-payment-infrastructure-national-economy).
- **source_class / document_kind:** `scheme` / operator launch announcement. **Publisher:** Payments Canada.
- **published_at:** 2026-11-09. **Launched:** 2026-11-09.
- **jurisdiction / scope:** Canada, national Real-Time Rail.
- **snapshot_id:** `P02-S046-20261116`. **Accessed:** 2026-11-16 Asia/Makassar. **Access:** direct HTML.
- **reviewed_scope:** Launch date, operating hours, ISO 20022 data, participation and fraud services.
- **limitations:** Availability depends on participation and rollout. [Week 46](../../Timeline/2026-W46.md).

### P02-S047 — Federal Reserve: FedNow intermediary-transfer final rule announcement

- **URL:** [Federal Reserve announcement](https://www.federalreserve.gov/newsevents/pressreleases/other20261201a.htm).
- **source_class / document_kind:** `regulator` / final-rule announcement. **Publisher:** Federal Reserve Board.
- **published_at:** 2026-12-01. **effective_from:** 30 days after Federal Register publication.
- **jurisdiction / scope:** United States, FedNow intermediary transfers.
- **snapshot_id:** `P02-S047-20261207`. **accessed_at:** 2026-12-07 Asia/Makassar. **access:** direct HTML.
- **reviewed_scope:** Final rule, intermediary and correspondent-bank use cases, effective-date formula.
- **limitations:** Announcement only; exact calendar effective date not independently established. [Week 49](../../Timeline/2026-W49.md).
