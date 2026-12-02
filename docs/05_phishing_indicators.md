# 5. Common Indicators of Phishing Emails

## Sender-related indicators
1. **Mismatched sender address** — display name claims to be a trusted brand, but the
   actual address is unrelated or suspicious (e.g. `support@micr0soft-help.ru`).
2. **Look-alike domains** — subtle misspellings (`paypa1.com`) or extra subdomains
   designed to look legitimate at a glance.
3. **Reply-To mismatch** — the "From" address looks fine, but replies are routed to a
   different address entirely.

## Content-related indicators
4. **Urgency and threats** — "your account will be suspended in 24 hours," "immediate
   action required."
5. **Generic greetings** — "Dear Customer" instead of the recipient's actual name.
6. **Poor grammar and spelling** — a weaker signal in modern, well-crafted attacks but
   still common and worth noting.
7. **Unusual requests** — being asked to pay via gift cards, wire transfer, or
   cryptocurrency, or to bypass normal approval processes.
8. **Too-good-to-be-true offers** — unexpected prizes, refunds, or rewards with no prior
   context.

## Link and attachment indicators
9. **Mismatched link text vs. actual URL** — hovering over a link reveals a destination
   different from what the text implies.
10. **Shortened URLs** (bit.ly, tinyurl) that hide the real destination.
11. **Unexpected attachments** — especially `.exe`, `.zip`, `.js`, or macro-enabled
    Office files (`.docm`, `.xlsm`).
12. **HTTP instead of HTTPS** on a page requesting credentials.

## Technical/header indicators
13. **Failed SPF/DKIM/DMARC authentication** — visible in email headers as
    `Authentication-Results: spf=fail` or similar (this links directly to the
    SPF/DKIM/DMARC analysis phase of this project).
14. **Received-path anomalies** — the email's routing history shows servers
    inconsistent with the claimed sender.

## Contextual indicators
15. **Unsolicited and unexpected** — an email, invoice, or document the recipient was
    not expecting.
16. **Pressure to bypass normal channels** — "don't tell your manager," "call me
    directly instead of replying" — a known Business Email Compromise (BEC) tactic.

## Mapping indicators to scenario difficulty

| Scenario | Indicators included | Count |
|---|---|---|
| Easy | urgency, generic greeting, too good to be true, Pressure to act quickly, reward | 5 indicators |
| Medium | Urgency, Mild fear, Authority | 2-3 indicators |
| Hard | Subtle sender domain typo | 1 indicator |

This gives a defensible, documented structure for explaining scenario design choices in
the final report: each scenario's difficulty is directly tied to how many — and which —
indicators were deliberately included or concealed.

## Sources
Ai resources e.g: Claude ai and Chat gpt combined