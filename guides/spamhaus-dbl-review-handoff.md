# A private issue template for a Spamhaus DBL review

A ticket titled “domain blocked” leaves the next engineer guessing. They need to know which domain was checked, what the official DBL entry said and whether anyone has completed the email step. The template below is designed for a **private** issue tracker. Its public copy contains only the fields. Keep verification links, credentials, raw message headers and customer email addresses out of an issue that other readers can see.

## What belongs in the ticket

```markdown
## Observation
- Domain or hostname named in the diagnostic:
- List named in the official result:
- Time checked, including time zone:
- What the affected user experienced:

## Findings
- Cause established, or evidence supporting a disputed listing:
- Repair completed and when:
- How the original symptom was retested:
- Change made to prevent recurrence:

## Follow-up
- Registered owner responsible for submission:
- Verification email received / link completed:
- Reference and outstanding question (private tracker only):
- Public registrant email enabled for this case? Owner for restoring privacy:
- Latest DBL result and time:
- Result of the original service test:
```

## Move the ticket forward

Start by checking the domain in the Spamhaus Reputation Checker. An IP-based listing belongs with the operator of that IP and its own listing instructions. For a confirmed DBL case, the technical owner fills in the findings and identifies anything that remains under investigation. The registered owner can use NiceNIC’s **Spamhaus Appeal** page to check status and open the official DBL details.

Use a working address the current form accepts. If the suspended-domain route requires making a working registrant email public, the owner can give consent in the account, check visibility and schedule the return to the previous privacy setting once the verification step is complete and the case permits it. Continue through the official acknowledgement and form, then follow the email link.

A completed repair, a verified mailbox and a removal decision are three separate entries in the ticket. Keeping the time beside each one gives the next engineer a practical answer when the customer asks why mail is still affected. [Account instructions](https://nicenic.com/support/How-to-Request-Spamhaus-DBL-Removal-from-Your-NiceNIC-Account-4895) · [Official listing lookup](https://check.spamhaus.org/)


## Worked example: one-minute removal

NiceNIC reports that this removal took about a minute. As with domain contact verification, the owner opened the email and followed its link. In the handoff record, distinguish the request being received, the removal confirmation and the fresh checker result. If Spamhaus opens a ticket for review, record that outcome and follow up there.

![After submission, Spamhaus asks the owner to check their email.](https://nicenicglobal.wordpress.com/wp-content/uploads/2026/12/clipboard.jpeg)

*After submission, Spamhaus asks the owner to check their email.*

![The owner receives a verification link for this request. Private details are hidden here.](https://nicenicglobal.wordpress.com/wp-content/uploads/2026/12/clipboard-1.jpeg)

*The owner receives a verification link for this request. Private details are hidden here.*

![After email verification, Spamhaus confirms that it processed the removal. Other servers may take time to update.](https://nicenicglobal.wordpress.com/wp-content/uploads/2026/12/clipboard-2.jpeg)

*After email verification, Spamhaus confirms that it processed the removal. Other servers may take time to update.*

![A fresh lookup for the same domain showed “has no issues” at the time of the check.](https://nicenicglobal.wordpress.com/wp-content/uploads/2026/12/clipboard-3.jpeg)

*A fresh lookup for the same domain showed “has no issues” at the time of the check.*
