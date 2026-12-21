---
layout: default
title: Privacy Policy
permalink: /privacy/
---

# Privacy Policy

**Effective December 21, 2026**

[Open Source Software Notice]({{ '/open-source/' | relative_url }}) ·
[Terms of Service]({{ '/terms/' | relative_url }})

## 1. Scope and accountability

This Privacy Policy explains how HighClaws collects, uses, discloses, protects, and retains personal information when you use the websites, AI sandbox environments, applications, APIs, storage, backup, browser, agent, integration, billing, and related services described in the [Terms of Service]({{ '/terms/' | relative_url }}) (collectively, the "Service").

HighClaws is operated by the individual identified as the **Operator and Privacy Officer** at the end of this Policy. In this Policy, "we," "us," and "our" refer to the Operator.

This Policy does not govern an independent third-party service, model provider, website, or integration. Its own terms and privacy policy apply.

This Policy also does not govern a copy of the HighClaws software that someone else hosts. The operator of that copy, not us, is responsible for the personal information it handles.

## 2. Key privacy information

- Conversation content and files are stored within your sandbox and its backup systems so the Service can function.
- Our model proxy temporarily processes and forwards prompts and output and records usage metadata such as token counts.
- We do not use conversation content to train our own models, serve advertising, or sell personal information.
- AI providers receive the content necessary to answer your requests and apply their own terms and privacy practices.
- We do not routinely inspect User Content. Human access is limited as described below.
- No system is completely secure. You must maintain independent backups and should not submit unnecessary sensitive information.

## 3. Information we collect

We collect the following categories, depending on how you use the Service.

### Account and identity information

- email address, internal account identifier, account creation and last-active timestamps, language preference, and authentication status;
- password hash when password authentication is used;
- Google or GitHub OAuth provider, provider identifier, and profile information returned with your authorization;
- normalized historical email identifiers used to prevent repeated-account and promotion abuse; and
- waitlist, invite-code, verification, support, and account-deletion information.

### Billing information

- selected plan, quantity, price, subscription and cancellation status, transaction and invoice identifiers, account credits, billing history, and limited payment-method details supplied by Stripe;
- billing email, billing country, tax status, and fraud-prevention signals where applicable; and
- payment disputes, corrections, refunds, and related communications.

Stripe processes complete payment-card information. We generally do not receive or store the complete card number.

### User Content and sandbox data

- prompts, conversations, AI output, files, code, websites, databases, credentials, configuration, scheduled tasks, tool results, browser state, and other content stored or processed in your sandbox;
- sandbox backups and metadata required to restore them;
- model, connector, messaging, API, and browser settings; and
- support material you choose to provide.

Conversation history may be stored persistently inside your sandbox and included in sandbox backups. We do not intentionally create a separate central copy of conversation content for analytics, advertising, sale, or model training.

### Usage, device, and security information

- IP address, browser and device type, operating system, timestamps, referring location, requested pages and endpoints, cookies, local-storage preferences, authentication events, and security logs;
- sandbox resource usage, quotas, backup status, model identifier, request count, prompt and completion token counts, latency, error status, and provider-routing metadata; and
- diagnostics reasonably necessary to maintain, secure, troubleshoot, and repair the Service.

Usage metadata is not intended to contain prompt or response content, although an error, diagnostic record, provider response, or user-supplied support report may inadvertently include limited content.

## 4. How we collect information

We collect information:

- directly from you;
- automatically when you access or operate the Service;
- from Google or GitHub when you authorize OAuth;
- from Stripe in connection with billing;
- from AI providers and integrations you select;
- from an organization administrator if an organization manages your account;
- from support and copyright complainants; and
- from lawful public, fraud-prevention, or security sources where reasonably necessary.

## 5. How we use information

We use personal information to:

- create, authenticate, secure, and administer accounts;
- provide sandboxes, storage, backups, browser access, AI routing, integrations, support, and billing;
- execute instructions and transmit information to providers selected or configured by you;
- measure quota and token use, enforce plan limits, and operate the courtesy inactivity-cancellation feature;
- process payments, renewals, credits, cancellations, corrections, refunds, and taxes;
- deliver authentication, operational, security, billing, waitlist, legal, and support messages;
- monitor performance, diagnose errors, maintain availability, and repair technical faults;
- detect, investigate, and prevent fraud, security incidents, infringement, and abuse;
- enforce the Terms and protect users, providers, infrastructure, rights, and safety;
- comply with tax, accounting, legal-process, regulatory, recordkeeping, and breach-notification duties; and
- establish, exercise, or defend legal claims.

We will obtain additional consent where required before using personal information for a materially new purpose.

## 6. AI processing and model providers

When you use an AI feature, the model proxy temporarily receives the prompt and relevant context, may translate it between compatible API formats, forwards it to the selected route, receives the output, and returns the output to your sandbox or connected interface.

We record usage metadata, including model identifiers and token counts, but do not use conversation content to train models, serve advertising, sell personal information, or intentionally create an additional central conversation archive.

Content may be processed by:

- [OpenRouter](https://openrouter.ai/), including the underlying model provider selected or routed for a request;
- [OpenCode](https://opencode.ai/), including models or services it makes available;
- [InferHub](https://inferhub.dev/), a model marketplace and routing service used for plan-included models, and the upstream subscription holders and model providers through which it routes a request;
- OpenAI or another provider that you connect, authorize, or select; and
- a fallback provider only where you have configured or been informed of that behaviour.

Those providers are independent. They may process, retain, review, disclose, or use information under their own terms, settings, and policies. Their practices may differ by model and may change without our control. Review provider settings and policies before use.

Do not submit sensitive, confidential, regulated, or third-party personal information to a model unless it is necessary, you have authority to do so, and you accept the provider's practices.

## 7. Human access to User Content

We do not routinely open or review user files or conversations.

Human access is limited to circumstances reasonably necessary for:

- support, diagnosis, repair, or maintenance authorized or requested by you;
- investigating a security incident, fraud, infringement, or suspected abuse;
- complying with a valid legal obligation; or
- responding to an emergency involving a serious threat to safety.

Technical faults and urgent online repair can make incidental access unavoidable. We limit access to what is reasonably necessary, use access controls, and do not use accessed content for unrelated purposes.

## 8. When we disclose information

We disclose personal information only as reasonably necessary:

- to service providers described below;
- to AI providers, websites, APIs, messaging services, or integrations at your direction;
- to an administrator of an organization-managed account;
- to a copyright or rights claimant where legally required or with appropriate safeguards;
- to professional advisers bound by confidentiality;
- in a financing, reorganization, sale, or transfer of the Service or business, subject to appropriate confidentiality and continued protection;
- in response to valid legal process or another lawful requirement;
- to investigate fraud, abuse, security incidents, or a violation of the Terms; or
- with your consent or at your direction.

We do not sell personal information for money and do not disclose it for cross-context behavioural advertising.

## 9. Service providers

We use the following material service providers:

| Provider | Purpose |
| --- | --- |
| [Hetzner](https://www.hetzner.com/) | Servers and infrastructure in Germany |
| Self-managed PostgreSQL | Central account, authentication, provisioning, configuration, and billing records |
| [Cloudflare](https://www.cloudflare.com/) | DNS, network security, content delivery, and object-storage services, including sandbox backups |
| [Stripe](https://stripe.com/) | Checkout, payment, subscription, invoice, tax, fraud, and billing processing |
| [Resend](https://resend.com/) | Authentication, operational, and support email delivery |
| [Google](https://policies.google.com/privacy) and [GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) | Optional OAuth authentication |
| [OpenRouter](https://openrouter.ai/privacy/) and [OpenCode](https://opencode.ai/legal/privacy-policy) | AI routing, models, and related processing |
| [InferHub](https://inferhub.dev/privacy) | Model marketplace and routing for plan-included models |

The providers and underlying AI model operators may use subprocessors. Provider participation can change as the Service evolves. We will update this Policy when a change materially affects how personal information is handled.

## 10. International processing

We operate from Ontario, Canada. Service data may be processed in:

- Canada, where the Operator is located;
- Germany, where Hetzner infrastructure is located;
- the United States, where several payment, identity, email, AI, and software providers operate; and
- other countries used by Cloudflare, AI model providers, model resellers and routing services such as InferHub, integrations, or their subprocessors.

Information outside your province or country is subject to the laws and lawful-access regimes of that jurisdiction. We use reasonable contractual, organizational, and technical measures appropriate to the nature and sensitivity of the information, but we cannot guarantee that foreign authorities or providers will handle information under rules identical to those in Canada.

## 11. Retention and deletion

We retain personal information only as long as reasonably necessary for the identified purposes, subject to the following operational limits:

| Category | Retention |
| --- | --- |
| Active sandbox files and conversation history | While stored by the user or needed to provide the active sandbox |
| Sandbox files and backups after sandbox or account deletion | Up to 30 days |
| Security, authentication, and login logs | Up to 90 days |
| Normalized historical email identifiers used for abuse prevention | Up to 2 years after account deletion |
| Payment, tax, accounting, dispute, and legally required records | Up to 7 years, or longer if required by law or an active proceeding |
| Support and legal correspondence | As long as reasonably necessary to resolve the matter and meet legal obligations |

Deletion from active systems and distributed backups may occur at different times within the stated period. We may retain information longer where reasonably necessary to comply with law, investigate fraud or security incidents, preserve evidence, collect amounts owed, resolve a dispute, or establish, exercise, or defend legal claims.

We may retain aggregated or de-identified information that no longer identifies an individual.

## 12. Security and user responsibility

We use reasonable safeguards appropriate to the nature and sensitivity of the information, including account authentication, access controls, isolated sandbox environments, encrypted network transport where supported, backups, logging, maintenance, and security monitoring.

No safeguard, transmission, storage system, sandbox, provider, or backup is completely secure. Security incidents, technical faults, data corruption, hardware failure, software defects, unauthorized access, and unsuccessful backup or restoration remain possible.

You are responsible for:

- protecting passwords, tokens, keys, and connected accounts;
- restricting access and permissions;
- avoiding unnecessary sensitive information;
- securing software and public services you operate; and
- maintaining independently restorable copies of important data outside the Service.

Where required by applicable law, we will record, assess, report, and notify affected individuals of a breach of security safeguards as soon as feasible.

## 13. Your rights and choices

Subject to applicable law, you may request:

- information about our handling of your personal information;
- access to personal information under our control;
- correction of inaccurate or incomplete information;
- withdrawal of consent, subject to legal or contractual restrictions and reasonable notice;
- deletion of your account or eligible personal information; and
- information about relevant service providers and international processing.

We may verify identity before responding. We may deny or limit a request where permitted or required by law, including where disclosure would reveal another person's information, confidential commercial information, security information, or legally privileged material.

We will respond within the period required by applicable law. Withdrawing consent or deleting information may prevent us from providing some or all of the Service.

You may disable non-essential browser storage through your browser and disconnect an optional provider or integration through available controls. Necessary security, billing, transactional, and legal messages cannot always be opted out of while an account or obligation remains active.

You may complain to us using the contact information below. You may also contact the [Office of the Privacy Commissioner of Canada](https://www.priv.gc.ca/en/report-a-concern/).

## 14. Cookies and local storage

We use cookies and similar browser storage for authentication, security, language, theme and interface preferences, session continuity, and other essential or functional Service operations.

We do not currently use third-party advertising cookies or sell cookie-derived information. Blocking essential cookies may prevent login or other features from working.

## 15. User-operated public services

If you use the Service to operate a website, application, bot, API, or other service for third parties, you are responsible for the personal information that your service collects or processes.

This Policy does not replace your own privacy notice, consent process, security program, data-processing agreements, retention schedule, or compliance obligations. You must ensure that your service and AI agents comply with applicable privacy and data-protection law.

## 16. Children

The Service is not directed to anyone under 18. We do not knowingly permit an individual under 18 to create an account.

If you believe a person under 18 has provided personal information, contact us so we can investigate and delete it where appropriate.

## 17. Changes to this Policy

We may update this Policy to reflect changes in the Service, providers, law, risk, or business practices. We will post the updated version and revise the effective date.

Where required, we will provide additional notice or obtain consent before a material change takes effect.

---

# Operator, Privacy Officer, and contact

- **Operator and Privacy Officer:** Wei Zhong, sole proprietor carrying on business under the registered name HIGHCLAWS
- **Ontario business identification number (BIN):** 1001689524
- **Registration effective date:** July 26, 2026
- **Mailing address:** 82 Waterloo St., Kitchener, Ontario N2H 3V4, Canada
- **Email:** [legal@highclaws.com](mailto:legal@highclaws.com)
