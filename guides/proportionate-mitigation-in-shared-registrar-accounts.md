# One Reported Domain, Hundreds of Customer Websites: Why Proportionate Abuse Handling Matters

For web hosting providers, domain resellers, and businesses managing large domain portfolios, choosing a domain registrar involves more than comparing registration and renewal prices. It also means considering what happens when an abuse report affects one domain within a much larger portfolio.

Imagine managing 500 customer websites under a single registrar account. One customer’s domain is reported for phishing. The registrar begins an investigation, reviews relevant account information, and checks whether other domains may be connected to the reported activity.

These are reasonable steps in responsible abuse management. However, the way an investigation develops into an enforcement decision can have significant consequences.

The operator has two urgent questions. Is anyone still reaching the phishing page? Which services would the proposed action affect?

For hosting providers, this is not simply a domain management issue. It is a business continuity concern.

## 1. Why a Single Domain Abuse Report Can Affect an Entire Business

Large domain portfolios often support interconnected business operations.

A hosting provider may manage hundreds of domains belonging to different customers, each operating independently. Although these domains may share a registrar account, they do not necessarily share the same ownership, website content, business activities, or security risks.

When one domain receives an abuse report, the investigation may reveal several possibilities:

- An isolated incident involving one customer's website.
- A compromised website or content management system.
- Multiple domains showing related suspicious activity.
- A broader pattern involving several domains or account activities.

These situations require different assessments and potentially different responses.

The effect depends on the measure. Restricting access to a management account can prevent an operator from changing settings or managing renewals while existing DNS records continue to work. A domain hold affects delegation and can interrupt services that rely on that domain. If multiple domains are affected, the operational consequences can include the following:

- **Website accessibility:** Legitimate customer websites may become inaccessible.
- **DNS availability:** Domain resolution and related services may be disrupted.
- **Business email:** Companies relying on affected domains for email communication may experience interruptions.
- **Domain management:** Customers may lose access to routine management activities, including renewals and configuration changes.
- **Customer relationships:** Hosting providers may face support escalations, operational costs, and reputational damage.

The original report may involve one domain, but the consequences of an unnecessarily broad restriction can reach many unrelated businesses.

This is why abuse handling and business continuity deserve to be considered together.

## 2. What ICANN Requires Registrars to Do About DNS Abuse

Section 3.18 of ICANN's Registrar Accreditation Agreement (RAA) covers reports involving gTLD names sponsored by the registrar.

Under Section 3.18.1, a registrar must publish an abuse contact, acknowledge receipt of reports and promptly take reasonable steps to investigate and respond. A reporter's exact URL, observation time and description of what a visitor saw can help an investigation even if the page later changes.

Under Section 3.18.2, when a registrar has actionable evidence that a gTLD name it sponsors is being used for DNS Abuse, it must act promptly and take measures reasonably needed to stop or disrupt that use. Phishing is one of the forms of DNS Abuse covered by the agreement.

Importantly, the agreement recognizes that mitigation measures may vary depending on the circumstances, taking into account:

- The cause and severity of the harm.
- The measures reasonably necessary to stop or disrupt the abuse.
- The possibility of associated collateral damage.

ICANN published its advisory on February 5, 2024. The contractual amendments took effect on April 5, 2024.

It also explains that registrars may consider information reasonably available to them, including nameserver information, account information, account activity, and relevant website content when investigating potential DNS Abuse.

This means an investigation may reasonably extend beyond the initial complaint when relevant information suggests broader risks.

However, there is an important distinction between investigating related account activity and automatically treating every domain in an account as involved in the same incident.

**A shared account can help a registrar find related activity. Evidence about the domains and their use should guide the scope of the response.**

Registrars must still assess the available evidence and determine appropriate mitigation measures based on the circumstances.

- [ICANN Registrar Accreditation Agreement – Section 3.18](https://itp.cdn.icann.org/en/files/accredited-registrars/registrar-accreditation-agreement-global-amendment-05apr24-en.htm)
- [ICANN Advisory: Compliance With DNS Abuse Obligations](https://www.icann.org/en/contracted-parties/advisories/documents/advisory-compliance-with-dns-abuse-obligations-in-the-registrar-accreditation-agreement-and-the-registry-agreement-05-02-2024-en)

## 3. Investigation and Enforcement Are Two Different Decisions

A responsible registrar needs to investigate potential abuse thoroughly. But the scope of an investigation and the scope of enforcement are not necessarily the same.

For example, consider a hosting provider managing 500 domains:

**Scenario A: An isolated incident**

One customer's website has been compromised and is being used to distribute phishing content. The registrar investigates the reported domain and identifies the relevant issue.

The other domains in the account show no supporting evidence of involvement.

In this situation, mitigation focused on the affected domain and the compromised website may be more appropriate than automatically restricting the entire account, depending on the circumstances and available mitigation options.

**Scenario B: Evidence of broader abuse activity**

An investigation identifies multiple domains with related suspicious activities and supporting evidence of abuse.

In this situation, the registrar may need to extend its investigation and take mitigation measures covering multiple domains or, where justified, account-level restrictions.

Both scenarios are hypothetical. Evidence connecting several domains can justify a broader response while action on an identified threat proceeds.

Instead, the assessment should consider the available evidence, the nature of the relationship between the domains, the severity of the risk, and the potential consequences of different mitigation measures.

Account-level restrictions can be appropriate when broader risks justify them. The important consideration is that the scope of enforcement should be supported by the findings rather than assumed from account association alone.

## 4. Considering Collateral Damage in Abuse Mitigation

One important concept in ICANN's DNS Abuse Advisory is **collateral damage**.

Collateral damage refers to unintended consequences that mitigation measures may have on legitimate services or content.

For example, a legitimate website may be compromised without the registrant's knowledge. The compromised website could then be used to distribute phishing content.

A domain hold can disrupt access to the phishing page through that name. It can also disrupt the legitimate website and email that depend on the same domain. The hosting provider or site operator can often remove an individual page.

ICANN specifically discusses these situations in its 2024 Advisory and recognizes that direct domain suspension may not always be the most appropriate mitigation measure for a compromised domain.

Depending on the circumstances, alternative responses such as notifying the registrant, website operator, or hosting provider may be considered.

If the phishing page remains accessible, the registrar should reassess promptly and take further effective action as needed. When the circumstances call for immediate domain-level action, the registrar can act while it investigates related domains.

The practical question is whether the action has interrupted the harm to visitors and what legitimate services it affects.

For businesses managing large domain portfolios, this distinction is particularly important.

## 5. NiceNIC's Guiding Principles for Abuse Handling

At NiceNIC, we believe that effective abuse prevention and legitimate business continuity should go hand in hand.

Our guiding principles are built around three considerations:

### Thorough Investigation

Abuse reports deserve serious attention.

Investigations should consider the reported domain, relevant account information, domain activity, and potential connections with other domains where appropriate.

The objective is to understand the full circumstances rather than assess a complaint in isolation.

### Evidence-Based Assessment

Domains should be assessed according to the available evidence and their relevant circumstances.

A domain sharing an account with another reported domain does not automatically establish that it is involved in the same abusive activity.

At the same time, evidence of broader patterns or related activity must not be overlooked.

### Proportionate Mitigation

Mitigation measures should reflect the evidence, severity of the issue, applicable requirements, and potential impact on legitimate services.

Individual domain restrictions, broader restrictions, and account-level measures may all be appropriate in different circumstances.

The objective is to address the identified risk effectively while avoiding unnecessary disruption to unrelated legitimate operations.

For a hosting provider, a useful incident record identifies the reported URL, the services affected by the action, who can make the repair, and how the parties can verify the outcome.

We recognize that responsible abuse handling requires continuous improvement in investigation, assessment, and mitigation practices.

## 6. What Hosting Providers Should Consider When Choosing a Registrar

Registration prices and technical capabilities remain important when selecting a domain registrar. However, businesses managing large portfolios should also understand how their registrar approaches abuse reports and operational continuity.

Here are several questions worth considering:

- **What does the registrar need to investigate a report?** An accessible reporting channel and clear examples help a reporter share evidence quickly.
- **Does it review relevant account information and potential domain connections?** Helps identify broader risks rather than overlooking related activity.
- **Does it assess the scope of enforcement according to the findings?** Reduces the risk of unnecessarily affecting unrelated domains.
- **Does it consider collateral damage?** Helps protect legitimate websites, DNS, and email services.
- **Are abuse handling procedures documented and communicated?** Helps customers understand how reports and restrictions are handled.

These considerations are particularly relevant to hosting companies, domain resellers, digital agencies, and enterprises managing multiple customer portfolios.

A registrar is not simply a place to purchase domain names. It is part of the infrastructure that supports a business's online operations.

Understanding how it handles abuse incidents before a problem occurs can help businesses make more informed infrastructure decisions.

## Conclusion: Security and Business Continuity Should Go Together

Serious or repeated abuse, broader security risks and applicable legal or registry requirements may justify measures extending beyond an individual domain.

However, an abuse report involving one domain should not automatically be treated as evidence against every other domain sharing the same account.

Thorough investigation, evidence-based assessment, and proportionate mitigation are important considerations in responsible domain management.

For hosting providers and enterprises managing hundreds of domains, the consequences of an abuse handling decision can extend far beyond the original complaint.

**A useful case record answers two questions. What stopped the abuse, and which customers or services did the action affect?**

These are NiceNIC's guiding principles for investigating reports and choosing an effective response.
