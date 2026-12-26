# OpenPay India 🇮🇳

### A free, open-source payment gateway platform for everyone in India

> **Mission:** Make digital payment acceptance accessible to every
> Indian --- from a student selling a handmade product to a local shop,
> freelancer, startup, or established business.

**Project status:** Concept / planning\
**License proposal:** Apache-2.0 (subject to maintainer decision)\
**Primary market:** India\
**Currency:** INR (₹)\
**Product principle:** No platform subscription fee. No artificial
feature lockouts. Transparent third-party processing costs.

------------------------------------------------------------------------

## 1. The idea

OpenPay India is a proposed, free-to-use payment platform that gives
merchants one simple place to create payment links, display QR codes,
accept supported online payment methods through authorised payment
partners, track transactions, and manage refunds and reconciliation.

The project aims to remove the software and subscription barrier that
can make payment tools difficult for small merchants to adopt.

It is **not a proposal to bypass banks, UPI, NPCI, RBI rules, KYC, or
payment-provider fees**. The safest initial model is to provide
open-source payment software and integrate with banks or RBI-authorised
payment aggregators. Merchants would onboard with the relevant regulated
provider, and funds would settle through that provider's approved
arrangements.

## 2. Who is it for?

-   Local shops and neighbourhood businesses
-   Home businesses and creators
-   Freelancers and independent professionals
-   Students and small project sellers, where legally eligible
-   Startups and early-stage companies
-   NGOs and community organisations, subject to applicable onboarding
    rules
-   Developers who want a self-hostable payment integration layer
-   Larger merchants that want transparent, extensible payment tooling

Availability of a payment method depends on the merchant's provider,
business category, KYC status, and eligibility.

## 3. What "free" means

OpenPay India's intended pricing promise is:

  -----------------------------------------------------------------------
  Item                                            OpenPay platform target
  ------------------------------ ----------------------------------------
  Account/dashboard software                                           ₹0

  Monthly subscription                                                 ₹0

  Payment link creation                                                ₹0

  QR/payment page creation                                             ₹0

  Basic API and webhooks                                               ₹0

  Basic transaction dashboard                                          ₹0

  Open-source self-hosted                                  ₹0 licence fee
  edition                        

  Third-party payment processing     At provider's actual applicable rate

  Optional hosting/support       Clearly disclosed; never required to use
                                                  the open-source edition
  -----------------------------------------------------------------------

**Important:** "Free gateway" means no fee charged by OpenPay for access
to its software. It does not mean every UPI, card, net-banking, wallet,
settlement, refund, chargeback, or cross-border transaction is
guaranteed to be free. Provider and bank charges, taxes, and eligibility
conditions must be shown clearly before a merchant activates a payment
method.

The product should never hide fees, add an undisclosed markup, or claim
that a payment rail is free without checking the current official terms.

## 4. Core features

### Merchant dashboard

-   Simple merchant profile and business settings
-   Transaction list with status, amount, date, and payment method
-   Search and filters
-   Downloadable CSV reports
-   Clear settlement and refund status where partner data is available

### Payment links

-   Create a payment link for a fixed amount or an allowed
    customer-entered amount
-   Add an order reference, description, and expiry
-   Share through a website, message, email, or social profile
-   Show a hosted checkout page with the merchant's identity and amount

### QR payments

-   Display a QR code supplied or approved through the integrated
    payment partner
-   Support dynamic order-linked QR flows where the provider supports
    them
-   Show payment confirmation only after verified server-side
    confirmation
-   Never treat a screenshot or customer-provided success screen as
    proof of payment

### Checkout and payment methods

Potential integrations, subject to provider approval and merchant
eligibility: - UPI - Cards - Net banking - Wallets or other methods
offered by the chosen authorised provider

OpenPay should not independently connect to or simulate a payment
network. Each payment method must use a documented, approved provider
integration.

### Developer tools

-   REST API
-   Test/sandbox mode
-   API key management and rotation
-   Signed webhooks with retry support
-   Idempotency keys to prevent duplicate order creation
-   SDK examples for common web stacks
-   Integration guides and sample checkout

### Refunds and disputes

-   Request a refund through the provider's supported API or dashboard
-   Track pending, successful, and failed refund states
-   Maintain an audit trail
-   Show dispute/chargeback information only when the provider supplies
    it
-   Never promise instant refunds or guaranteed dispute outcomes

## 5. Proposed user journey

1.  A merchant creates an OpenPay account.
2.  The merchant reads the fee and eligibility information.
3.  The merchant completes onboarding and KYC directly with the
    regulated payment partner, as required.
4.  The partner approves the merchant and provides the permitted
    integration credentials.
5.  The merchant connects the approved account to OpenPay.
6.  The merchant creates a payment link, checkout, or supported QR.
7.  A customer pays using a method enabled for that merchant.
8.  OpenPay verifies the payment status using authenticated
    server-to-server provider notifications and/or status APIs.
9.  The dashboard updates the order and displays settlement information
    supplied by the provider.

**Money flow:** Customer → regulated payment provider / acquiring bank
flow → merchant settlement account, according to the provider's approved
arrangement. OpenPay's initial software-only model should not receive,
pool, store, or settle customer funds.

## 6. Suggested architecture

A modular architecture keeps the platform maintainable and makes it
possible to add providers without rewriting the whole product.

``` text
Merchant Dashboard / Merchant Website
                 |
          OpenPay API
                 |
      Authentication & Access
                 |
       Orders / Payment Service
                 |
        Provider Adapter Layer
          /       |        \
   Provider A  Provider B  Provider C
   (authorised payment partners)
          \       |        /
       Verified Webhook Handler
                 |
       Transaction State Engine
                 |
       Database + Audit Records
                 |
       Dashboard / Reports / Alerts
```

### Suggested technology stack

  Layer             Suggested option
  ----------------- -----------------------------------------------
  Frontend          Next.js + TypeScript
  Backend           Node.js + TypeScript
  API               REST
  Database          PostgreSQL
  Background jobs   Redis-backed queue, if needed
  QR rendering      Maintained QR-code library
  Authentication    Secure sessions + MFA support
  Deployment        Docker; merchant/self-hosted option
  Testing           Unit, integration, webhook and security tests

These are starting choices, not mandatory dependencies. The
implementation should remain modular and use maintained,
security-supported versions.

## 7. Security and trust requirements

Payments require a higher security standard than an ordinary CRUD
application.

-   Never store customer UPI PINs, card PINs, CVVs, OTPs, or
    internet-banking passwords.
-   Do not collect or proxy sensitive payment credentials unless a
    compliant, provider-approved flow explicitly requires it.
-   Keep provider secrets on the server; never expose secret keys in
    browser code or mobile apps.
-   Verify webhook signatures using the provider's documented method.
-   Make webhook processing idempotent and safe to retry.
-   Use HTTPS, secure cookies, access controls, rate limits, and audit
    logs.
-   Encrypt sensitive data at rest and in transit.
-   Store only the minimum data needed for the product.
-   Separate test and live credentials and environments.
-   Provide account deletion and data-retention processes consistent
    with applicable law.
-   Conduct independent security reviews before production use.
-   Have an incident response and vulnerability disclosure process.

A payment must be marked successful only after trusted provider-side
confirmation. A redirect to a "success" page is not sufficient.

## 8. Compliance-first operating model

India regulates payment activities. The exact obligations depend on what
the company actually does, the flow of funds, the payment methods, and
its contractual relationships.

The initial product should therefore operate as **software for merchants
connecting to regulated providers**, not as an unlicensed entity
collecting, pooling, or settling payments.

Before launch, obtain specialist Indian payments-law advice and written
confirmation from each proposed provider about the permitted integration
and business model. Do not assume that calling a product a "gateway" or
"technology platform" removes regulatory obligations.

Key areas to review include:

-   RBI's current Payment Aggregator directions and authorisation
    framework
-   Merchant due diligence and KYC performed by the responsible
    regulated provider
-   Escrow and settlement requirements where applicable to the regulated
    entity
-   Payment authentication and security requirements
-   PCI DSS scope where card data is involved
-   Applicable privacy, cybersecurity, consumer-protection, tax, and
    record-retention rules
-   Provider contracts, prohibited-business rules, refunds, disputes,
    and chargebacks

**Official reference:** [RBI --- Master Direction on Regulation of
Payment
Aggregators](https://rbi.org.in/SCRIPTS/BS_ViewMasDirections.aspx?id=12896).
Regulations can change; verify the latest version before implementation
or launch.

## 9. Sustainable funding without charging merchants a platform fee

A free platform still has operating costs: development, hosting,
monitoring, support, security reviews, and legal work.

Possible transparent funding options: - Voluntary donations and
community sponsorship - Grants and open-source ecosystem funding -
Optional paid hosting for merchants who do not want to self-host -
Optional enterprise support and custom integration work - Sponsorships
that do not influence payment routing or merchant choice

The core open-source software should remain usable without a paid
subscription. Optional services must be clearly separated from payment
processing charges.

## 10. MVP roadmap

### Phase 0 --- Research and validation

-   Confirm the software-only operating model with Indian payments
    counsel.
-   Interview small merchants about their current payment workflow.
-   Identify providers that permit the intended integration.
-   Compare onboarding, fees, settlement, refund, webhook, and support
    terms.
-   Publish a transparent fee and eligibility comparison.

### Phase 1 --- Local prototype (no real money)

-   Merchant dashboard
-   Mock provider adapter
-   Test orders and payment states
-   Payment-link page using simulated payments
-   Webhook signature and idempotency test harness
-   Audit logs and basic reports

### Phase 2 --- Approved provider sandbox

-   Integrate one provider's official sandbox
-   Implement its documented onboarding and checkout flow
-   Verify signatures and payment status server-side
-   Test failures, duplicate notifications, refunds, and retries

### Phase 3 --- Limited production pilot

-   Proceed only after legal, provider, security, and operational
    approvals
-   Onboard eligible pilot merchants through the provider
-   Monitor settlement reconciliation and support issues
-   Publish clear fees, limitations, and service status

### Phase 4 --- Expand responsibly

-   Add more approved provider adapters
-   Improve reporting and accessibility
-   Add SDKs and plugins
-   Offer a self-hosted deployment guide
-   Commission regular security reviews

## 11. What this project will not do

-   It will not bypass RBI authorisation or provider onboarding.
-   It will not promise zero processing costs for every payment method.
-   It will not hold or pool customer money in the software-only MVP.
-   It will not fake payment success or rely on screenshots as
    confirmation.
-   It will not scrape consumer banking apps or automate unauthorised
    transactions.
-   It will not store UPI PINs, OTPs, card PINs, or CVVs.
-   It will not hide provider charges or mislead merchants about
    settlement times.

## 12. Success measures

-   Number of eligible merchants who successfully complete provider
    onboarding
-   Time required to create a first payment link
-   Payment status accuracy and webhook delivery reliability
-   Reconciliation accuracy
-   Refund status visibility
-   Platform uptime and incident response
-   Merchant understanding of all applicable fees
-   Number of merchants using the free self-hosted or hosted software

## 13. Contributing

Contributions are welcome in documentation, accessibility, frontend,
backend, testing, translations, and security review.

Before submitting code: 1. Open an issue describing the change. 2. Never
include real payment credentials, customer data, or production
transaction details. 3. Add tests for payment-state and webhook changes.
4. Document provider-specific assumptions. 5. Do not add a provider
integration without confirming its official API terms and approval
requirements.

Security vulnerabilities should be reported privately to the maintainers
using the project's published security contact, not in a public issue.

## 14. Disclaimer

OpenPay India is a proposed software project, not a bank, UPI app,
payment aggregator, payment gateway authorisation, or financial
institution. This README describes a concept and a possible compliant
architecture; it does not establish regulatory approval, provider
partnerships, free transaction eligibility, or production readiness.

No real payments should be accepted until the operating model, provider
agreements, legal requirements, security controls, and production
approvals have been independently verified.

------------------------------------------------------------------------

## Vision

**Payment tools should be accessible. Pricing should be transparent.
Small businesses should not need an expensive software subscription just
to accept digital payments.**

OpenPay India aims to make the software layer free and open while
respecting the real costs, rules, and security responsibilities of
India's payment ecosystem.
