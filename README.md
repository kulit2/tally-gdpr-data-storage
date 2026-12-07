# Tally.so GDPR Compliant? Yes — Where Your Form Data Is Stored, Whether You Must Sign the DPA, and Which Plan You Need (Free vs Pro vs Business)

Tally answers this one itself, in one word: "Yes. Tally is based in Belgium (EU) and complies with the GDPR framework." The company is Tally BV in Ghent, form data is encrypted in transit and at rest and stored in Europe, and a Data Processing Agreement is built into the terms you accept when you create an account. No signature, no sales call.

The part the FAQ doesn't spell out is where compliance becomes your job. Tally is the processor of respondent data; you are the controller. Where your data physically goes changes when you switch on email notifications or payments. The automatic deletion feature that satisfies the GDPR storage-limitation principle sits in the most expensive plan. Below is what is verifiable, what it costs, and who should pick something else.

> **Quick verdict**
> - Simple contact form, badge doesn't bother you: **Free**.
> - Most teams collecting personal data from EU residents: **Pro at $29/month, or $24/month billed yearly ($290/year)**. Custom domain, badge removed, confirmation emails from your own domain.
> - You need submissions auto-deleted after a set period, or respondent email verification: **Business at $89/month, or $74/month billed yearly ($890/year)**. There is no tier in between.
> - 👉 [See current Tally plans and pricing](https://tally.cello.so/WVJISjtLWDg)

## All three Tally plans, side by side

| Plan | What changes for data handling | Price | Best for | Get it |
| --- | --- | --- | --- | --- |
| **Free** | Unlimited forms and submissions under fair use. Consent fields, password protection, reCAPTCHA v2 block, webhooks, API. 10 MB per file. "Made with Tally" badge on every page. | $0, no time limit | Contact forms, waitlists, low-volume collection where the badge is fine | [Free plan](https://tally.cello.so/WVJISjtLWDg) |
| **Pro** | Custom domain, badge removed, unlimited team members, partial submissions, custom CSS, custom notification emails, respondent confirmation emails from your own domain, no per-file upload limit, drop-off analytics, GA and Meta Pixel, 30-day version history | $29/month or $290/year ($24/month billed yearly) | Public-facing forms that represent your brand | [Pro plan](https://tally.cello.so/WVJISjtLWDg) |
| **Business** | Everything in Pro, plus per-form retention rules that delete submissions automatically, respondent email verification (6-digit code), 90-day version history | $89/month or $890/year ($74/month billed yearly) | Teams whose retention policy has to run without anyone remembering it | [Business plan](https://tally.cello.so/WVJISjtLWDg) |

Business adds exactly three things over Pro. If neither automatic deletion nor email verification is on your requirements list, the extra $60/month buys you nothing.

A second set of limits applies across all plans:

| Limit | What it means in practice |
| --- | --- |
| Fair use | Sustained use above roughly 50,000 submissions/month, 50,000 notification emails/month, 100 GB of uploads/month or 500 GB stored triggers a custom plan proposal. Tally says it reaches out after three to four consecutive high-volume months; the custom plan bills quarterly on top of your subscription, and declining gets you time to migrate. |
| File uploads | Free caps each file at 10 MB with no cap on file count. Pro and Business remove the per-file limit. Links to uploaded files inside integrations such as Google Sheets carry an access token, so anyone who can open the sheet can open the file. |
| Spam | One documented tool: a reCAPTCHA v2 block you add to the form yourself, free on every plan. No honeypot, no automatic submission filtering. Duplicate prevention, password protection and closing a form by submission count or date are separate controls. |
| API and webhooks | Webhooks on every plan, JSON POST with an optional signing secret, 10-second timeout, five retries. The API allows 100 requests a minute and can read, list and delete submissions, but has no endpoint for creating them. |

## Four things "GDPR compliant" actually covers here

### 1. Where the data sits, and the two exceptions

Form data and storage run on Google Cloud in Belgium. File uploads sit on Cloudflare in the EU. That is the default for every plan, including Free.

Two optional features move data to US providers. If you switch on email notifications, they go out through SendGrid. If you take payments, the payment block runs through Stripe. Both are named on Tally's subprocessor list and both are marked as opt-in. Sentry, Missive, Mixpanel, Tinybird, UserJot, Plausible, Cello, Google AI Studio and turbopuffer are also listed; Tally states the analytics, error-monitoring and support tools don't process form submission content.

One more fact worth having in front of you during procurement: Tally BV is not a participant in the EU–US Data Privacy Framework. A check of the official participant list finds no entry for Tally.so or Tally BV (the "Tallyfy, Inc." listing is a different company). That doesn't make a transfer unlawful, but it means the safeguard is the DPA and standard contractual clauses, not a certification you can point at.

So "EU-only" holds if you keep email notifications and payments switched off. Turn them on and traffic crosses to the US.

### 2. The DPA needs no signature, but the annex is not the whole story

Creating a Tally account means accepting the terms and conditions. Professional users accept the DPA at the same moment, on behalf of their company, and Tally states plainly that signing the document is not necessary. That handles the Article 28 paperwork for most small teams in about zero minutes.

The gap shows up when a client asks who the subprocessors are. The DPA itself names categories only: hosting, payment, communication. The named list lives on the separate GDPR help page. If your customer's security questionnaire demands a named subprocessor annex, you copy that list out yourself and paste it into your own privacy policy. Budget twenty minutes and one round of internal review for it.

Roles are clean, and worth writing down correctly in your own records. For form responses, you are the controller and Tally is the processor, storing data on your behalf. For your registration and account data, Tally is the controller. Tally also states it doesn't sell personal data or use it for marketing or advertising.

### 3. Deletion and retention: manual is free, automatic costs $89/month

Delete a response and it's gone from your account immediately, and permanently out of Tally's backups within 90 days. Emptying the Trash yourself finishes the job sooner.

Deleting submissions on a schedule is a different story. Per-form retention rules that automatically delete submission data after a set period are a Business feature. On Free and Pro, retention is a calendar reminder and a human being. For a team collecting applications, event registrations or health-adjacent data, that difference is the whole compliance argument for the $89 plan.

Account-level retention sits in the privacy notice: account data is kept 90 days after you delete your account, payment records for 7 years, usage data for 2 years. Belgian law applies, the courts of Ghent have jurisdiction, and complaints go to the Belgian Data Protection Authority.

👉 [Compare the plan that includes automatic retention rules](https://tally.cello.so/WVJISjtLWDg)

### 4. Consent: the tool gives you fields, not a policy

Tally lets you add custom consent fields, password-protect a form, and verify respondent email addresses on Business. What it can't do is decide what your consent language says.

Tally's own GDPR guide lists the mistakes it sees most: collecting more data than the purpose needs, pre-ticked checkboxes, bundling several purposes into one box, a missing or vague privacy notice, consent that's hard to withdraw, and keeping data past its purpose. Becky Stables of Catalyst BI puts the standard in one line in that same guide: "GDPR mandates that consent must be freely given, specific, informed, and unambiguous."

Practically, that means separate checkboxes for separate purposes, nothing pre-ticked, a link to your privacy policy on the form itself, and a retention period you can actually enforce. Tally supports all of it. None of it happens by default.

## What the plans cost over a year

The yearly prices are real discounts, and the arithmetic is simple. Pro at $29/month for twelve months is $348; the annual plan is $290, so yearly billing saves $58. Business at $89/month is $1,068 for a year against $890 annually, a saving of $178. Tally describes the annual discount as roughly 17%, or two months free, and bills in USD or EUR depending on where you are.

Education and nonprofit customers get 30% off Pro, which works out to $20/month or $203/year. The education discount runs for one year; the nonprofit discount has no deadline; both apply only to a first Pro purchase.

The refund policy is the part to read before you pay annually. There's no free trial, and Tally doesn't refund for late cancellation, unused time or a change of mind. Refunds are limited to a prolonged outage that stops you using the service. Cancel and your paid features keep working until the billing period ends. Liability under the terms is capped at three months of fees.

That combination argues for a specific sequence: run one month at $29, confirm the forms behave the way you need, then switch to annual billing and bank the $58. Paying $290 up front for a product you haven't used, with no refund path, is the one purchase shape this pricing doesn't reward.

👉 [Start with a monthly Pro plan and switch to yearly later](https://tally.cello.so/WVJISjtLWDg)

## Where Tally falls short

**Certifications.** Tally publishes no SOC 2, ISO 27001 or HIPAA certification of its own. Its DPA says it reviews subprocessors' ISO 27001 or SOC 2 reports where available, which covers the vendors underneath, not Tally. If your security review requires a certificate with the vendor's name on it, this ends the evaluation.

**Your own HTML forms.** Tally is a hosted builder. The form lives on a tally.so link, a custom domain on Pro, or an iframe embed. The API can read, list and delete submissions but cannot create them, so pointing your existing form's action at Tally isn't an option.

**Serious spam.** One reCAPTCHA v2 block that you add yourself. High-traffic public forms with a history of spam attacks need more than that.

**Certain data types.** Tally's terms forbid collecting passwords, card numbers, bank account numbers or Social Security numbers in any Tally form. KYC-style intake is out regardless of which plan you buy.

**The form's home.** Embeds are iframes loaded by Tally's widget script. If your legal team wants the form rendered inside your own markup, that's a form backend, not a form builder.

## How the EU data question compares

Two structural differences matter more than feature lists here. Typeform offers an EU data center only on its Enterprise tier and otherwise stores data in the US with transfer safeguards. Jotform stores EU data in Germany, selects the EU location automatically for EU accounts and lets others choose it, and offers a self-serve DPA plus automatic deletion rules. Feathery offers regional storage across the EU and UK; Cognito Forms hosts on Microsoft Azure without a location choice.

Treat competitor pricing in Tally's own comparison article as marketing until you check it on the vendor's site, since Tally is describing rivals in its own content. The structural points above are the ones that decide whether a tool can meet an EU data-residency requirement at all.

## FAQ

**Is Tally GDPR compliant?**
Tally states it complies with the GDPR framework as a Belgian company, with form data encrypted in transit and at rest and stored in Europe, and a DPA included in its terms. Compliance for your specific forms still depends on your consent language, retention rules and what you collect.

**Do I need to sign the DPA?**
No. Accepting Tally's terms when you create an account binds professional users to the DPA on behalf of their company. Tally states that signing the document is not necessary.

**Where is form data stored?**
On Google Cloud in Belgium for form data and storage, and on Cloudflare in the EU for file uploads. Email notifications route through SendGrid and payment forms through Stripe, both US providers and both opt-in.

**Does Tally delete data automatically?**
Only on Business ($89/month or $890/year). On Free and Pro you delete responses yourself; anything you delete leaves Tally's backups within 90 days, or immediately if you empty the Trash.

**Which plan do I need for GDPR?**
Free handles simple collection with consent fields and password protection. Pro adds a custom domain and confirmation emails from your own domain. Business is the one to pick if you need scheduled deletion of submission data or email verification.

## Which plan to pick

Match the plan to what you actually collect. A contact form or newsletter signup with no sensitive fields: Free, with a consent checkbox and a privacy policy link. A public-facing form under your own domain, with confirmation emails that shouldn't come from tally.so: Pro at $29/month, or $290/year once you've tested it. Applications, registrations or anything with a retention obligation you'd rather automate: Business at $89/month, or $890/year.

Two checks before you pay. First, decide whether email notifications and payment blocks will be switched on, because that's what moves data to US subprocessors and what your privacy policy has to disclose. Second, if a client will ask for a named subprocessor list, pull the current list off Tally's GDPR page and paste it into your own documentation now, not during their onboarding.

👉 [Check the current Tally plans and pick the one that matches your forms](https://tally.cello.so/WVJISjtLWDg)
