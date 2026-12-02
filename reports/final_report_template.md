# Final Assessment Report

**Project title:** Design and Implementation of a Phishing Awareness and Email Security
Assessment System

**Assessed by:** Onuabuchi Fidelis Igwe

**Date:** December 2, 2026

---

## 1. Executive Summary

This project designed, built, and ran a controlled phishing awareness simulation to
evaluate how real users recognise and respond to suspicious emails. Using GoPhish hosted
on a Kali Linux virtual machine, three email scenarios of increasing difficulty (an
obvious reward scam, a plausible internal IT request, and a subtle shared-document
email) were sent to two consenting participants over a 24-hour window.

The results showed a 100% click rate across all three scenarios, regardless of how many
warning signs were present, but a 0% rate of data submission on the fake landing page in
every case. This indicates that email-level judgement and login-page-level judgement
behave differently: participants did not catch any of the three emails while reading
them, but did hesitate once presented with an unfamiliar login screen. A supporting
check of email authentication (SPF/DKIM/DMARC) on the sending domain found that even a
major provider like Google uses a monitor-only DMARC policy on its primary domain,
reinforcing that technical safeguards alone cannot be assumed to be fully enforced.

The key recommendation arising from this project is that organisations should not rely
on user vigilance as a first line of defence. Instead, technical controls — enforced
DMARC policies, link-scanning, and mandatory multi-factor authentication — should be
treated as the primary safeguard, with user awareness training as a complementary,
ongoing measure rather than a standalone solution.

## 2. Introduction and Objectives

This project set out to develop a controlled phishing awareness simulation to evaluate
how users recognise suspicious emails, identify social engineering techniques, and
respond to potential phishing attempts. The work was carried out in eight stages:
researching phishing techniques, identifying common indicators, building a safe
simulation environment, designing three scenarios of increasing difficulty, running the
simulation with consenting participants, analysing the results, producing an awareness
guide, and recommending email security controls.

The environment used GoPhish as the simulation platform, hosted on a Kali Linux virtual
machine, with Gmail's SMTP relay used for sending and a locally-hosted fake login page
used to safely observe participant behaviour without ever capturing real credentials.

## 3. Ethics and Consent

This project required explicit, informed consent from every participant before any
simulated phishing email was sent. Two volunteers agreed to take part after being told
they would receive a small number of test emails over a short period, that no real
passwords or personal data would be collected, and that results would be reported
anonymously.

The landing page used in this simulation was deliberately configured with both "Capture
Submitted Data" and "Capture Passwords" switched off, meaning that even when a
participant reached the fake login page, nothing they typed was ever recorded — only the
fact that a click or submission attempt occurred. No real third-party organisation was
impersonated in any scenario; all sender names and domains used were invented for this
project. A debrief was prepared to inform participants of the test's true purpose
immediately after the simulation window closed.

## 4. Simulation Architecture

The simulation used GoPhish running on a Kali Linux virtual machine to manage email
templates, participant groups, and campaign tracking. Outbound email was sent via a
Gmail SMTP relay (port 465, authenticated with an app password), and clicked links
directed participants to a locally-hosted fake login page. Because both participants
were on the same local network as the Kali VM, a local IP address was used directly in
the campaign configuration rather than a public tunnelling service.

[View Simulation Architecture](../docs/architecture.png)

The flow of the system was: GoPhish sends an email to a participant's inbox; if the
participant clicks the embedded link, their browser is directed to the fake landing
page; whether the page is only viewed or a submission is attempted, GoPhish logs the
event back to the campaign dashboard. At no point does the system record actual
credential values.

## 5. Scenario Design

Three scenarios were designed, each relying on a different psychological tactic and
containing a deliberately different number of phishing indicators, in order to test
whether detection improved or worsened as the email became more subtle:

| Scenario | Difficulty | Primary tactic | Indicators included |
|---|---|---|---|
| 1 | Easy | Reward + Urgency | 4 (generic greeting, urgency, reward, deadline pressure) |
| 2 | Medium | Authority + Urgency | 2-3 (urgency, authority framing) |
| 3 | Hard | Curiosity only | 1 (a subtle sender domain typo) |

Scenario 1 impersonated a rewards programme offering a gift card. Scenario 2
impersonated an internal IT department requesting a password reset. Scenario 3
impersonated a colleague sharing a document, using a sender address with a single
near-identical domain typo and no urgency or pressure cues at all. Full scenario text
and design rationale are documented in [View Scenario](../findings/scenario_design_template.md)
## 6. Results and Analysis

| Scenario | Difficulty | Sent | Opened | Clicked | Submitted |
|---|---|---|---|---|---|
| 1 | Easy | 3 | 3 | 3 | 0 |
| 2 | Medium | 3 | 3 | 3 | 0 |
| 3 | Hard | 3 | 3 | 3 | 0 |

Both participants clicked the link in all three scenarios regardless of difficulty,
producing a 100% click rate overall. This was unexpected, since Scenario 1 contained
four fairly obvious red flags while Scenario 3 relied on only one subtle cue — the
number of warning signs present did not appear to affect whether the email was clicked.

Notably, neither participant submitted any information on the fake landing page in any
scenario. This suggests that suspicion was triggered specifically upon seeing an
unfamiliar login screen, even though it had not been triggered earlier while reading the
email itself. This points to a practical insight: for this group, the moment immediately
before entering credentials functioned as an effective final checkpoint, even when
earlier warning signs were missed.

Limitations of this dataset include its small sample size (two participants), the fact
that participants were informed in advance of the general test window as part of the
consent process, and the possibility of order effects since all three scenarios were
sent to the same two people within a short period. Full analysis and discussion are
available in [View Findings](../findings/results_analysis_template.md)
## 7. Email Authentication Analysis (SPF/DKIM/DMARC)

A DNS lookup of the sending domain used for this project (gmail.com) was performed using
the `dig` command-line tool, cross-checked with the browser-based tool MXToolbox. The
domain was found to have a valid SPF record (delegated to Google's own infrastructure)
and a configured DMARC record. However, the DMARC policy for the primary domain was set
to `p=none` — monitor-only — meaning authentication failures are logged but not actively
blocked.

This finding is significant: it shows that even a large, security-conscious provider
does not always enforce the strictest possible email authentication policy on its main
domain. It reinforces a theme from the simulation results — that technical safeguards,
even when present, cannot be assumed to be fully enforced, and should be verified rather
than taken for granted. Full output is available in [View SPF/DMARC.DKIM Evidences](../evidence/spf_dkim_dmarc/)

## 8. Phishing Detection Awareness Guide

An educational guide was developed for end users, covering what phishing is, how to
recognise common indicators, and what to do if a suspicious email is encountered. The
guide directly incorporates this project's own finding that email-level red flags were
not sufficient to prevent clicks, and emphasises the login-page moment as a critical
final opportunity to stop before any damage occurs. The full guide is available in
[View Report](../reports/phishing_awareness_guide_template.md)

## 9. Email Security Recommendations

Based on the combined findings of the simulation and the authentication analysis, the
following controls are recommended:

1. **Move DMARC policies toward enforcement** (`p=quarantine` or `p=reject`) rather than
   monitor-only, once legitimate mail sources are confirmed.
2. **Ensure DKIM signing is enabled** on all outbound mail streams, including
   third-party services sending on an organisation's behalf.
3. **Deploy link-scanning and URL rewriting**, since this simulation showed a 100% click
   rate regardless of scenario difficulty — manual link inspection by users cannot be
   relied upon alone.
4. **Enforce multi-factor authentication everywhere**, since it is the last line of
   defence if a user does click through and attempts to log in on a fraudulent page.
5. **Add an external-sender banner** to flag emails originating from outside the
   organisation, directly addressing the kind of internal-impersonation attack used in
   Scenario 3.
6. **Continue recurring, scenario-based awareness training**, since this project
   demonstrated that knowing phishing indicators in theory did not prevent clicks in
   practice — ongoing, varied exposure is needed to build habitual caution.

[View Remediation](../remediation/remediation_guidance.md) 

## 10. Conclusion

This project demonstrated that even a small-scale, well-designed phishing simulation can
reveal meaningful gaps between theoretical awareness and real behaviour. Despite
deliberately varying the number of red flags across three scenarios, click rates
remained constant at 100%, while the point of attempted credential entry proved to be a
more effective — if imperfect — safeguard. Combined with the finding that even major
email providers do not always enforce strict authentication policies, this project's
central conclusion is that organisations must treat user training as one layer among
several, not a substitute for strong technical controls such as enforced email
authentication, link scanning, and mandatory multi-factor authentication.

## Appendices
- Appendix A: Consent tracking table (anonymised) — [View Consent Tracking](../docs/03_consent_and_ethics.md)
- Appendix B: Full scenario screenshots — [View Scenario Evidences](../evidence/scenarios/)
- Appendix C: Raw simulation dashboard results — [View Simulation Results Evidences](../evidence/simulation_results/)
- Appendix D: SPF/DKIM/DMARC raw output — [View SPF/DMARC.DKIM Evidences](../evidence/spf_dkim_dmarc/)
