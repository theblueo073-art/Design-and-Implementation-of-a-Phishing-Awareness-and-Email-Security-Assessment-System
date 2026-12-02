# Email Security Recommendations

## SPF/DKIM/DMARC analysis

A DNS lookup was performed on archivemystery3@gmail.com (the domain used as the sending account for this
project's simulation), using the `dig` command-line tool:

```
dig TXT gmail.com +short
dig TXT _dmarc.gmail.com +short
```

**Results:**
- **SPF:** `v=spf1 redirect=_spf.google.com` — a valid SPF record is present, delegating
  the list of approved sending servers to Google's own infrastructure.
- **DMARC:** `v=DMARC1; p=none; sp=quarantine; rua=mailto:mailauth-reports@google.com` —
  a DMARC record exists, but the policy for the main domain is set to `p=none`
  (monitor-only, no enforcement), while subdomains are set to `sp=quarantine`.

**Finding:** Even a major, security-conscious provider like Google uses a monitor-only
DMARC policy on its primary domain. This means an email that fails SPF/DKIM checks while
claiming to be from gmail.com is not automatically blocked or sent to spam — it is only
logged for later review. This demonstrates that having SPF/DKIM/DMARC records configured
is not the same as having them actively enforced, and reinforces why user-side
vigilance and other technical controls remain necessary even on well-protected domains.

## Recommendations

Based on both the simulation results and this authentication analysis, the
following controls are recommended:

### 1. Move DMARC policies toward enforcement
Organisations should progress their DMARC policy from `p=none` to `p=quarantine` and
eventually `p=reject` once they are confident all legitimate mail sources are accounted
for. A monitor-only policy provides visibility but no actual protection against
spoofing.

### 2. Enable DKIM signing on all outbound mail
Ensure DKIM is correctly configured and signing every outbound message, including mail
sent through third-party services (e.g. marketing or support platforms) on behalf of the
domain.

### 3. Deploy link-scanning and URL rewriting
Since my project's simulation showed a 100% click rate across all three scenarios
regardless of how many warning signs were present, relying on users to visually inspect
links is not sufficient. Automated link-scanning (rewriting links so they are checked
against threat intelligence before the user is allowed through) would have intercepted
every click in this simulation before it reached the fake landing page.

### 4. Enforce multi-factor authentication (MFA) everywhere
Because this simulation showed that users will click through to a fake login page
regardless of scenario difficulty, MFA is critical as a final safeguard. Even if a user
enters credentials on a phishing page, MFA prevents the attacker from completing account
takeover with the stolen password alone.

### 5. Add an external-sender banner
A simple visual warning ("This email originated from outside the organisation") on all
external emails would have been directly relevant to Scenario 3's design, since it
exploited an email appearing to come from an internal colleague's domain.

### 6. Continue regular, varied awareness training
While this simulation showed that awareness of phishing indicators (Steps 1-2) did not
prevent clicks, this does not mean training is worthless — it means a single round of
general awareness is not enough. Recurring, scenario-based training (similar to this
project's own three-tier difficulty structure) helps build habitual caution over time
rather than one-off knowledge that doesn't transfer to real situations.

### Summary table
| Recommendation | Addresses | Priority |
|---|---|---|
| Move DMARC to p=quarantine/reject | Domain spoofing (Scenario 3 style attacks) | High |
| Enable DKIM on all outbound mail | Email tampering/spoofing | High |
| Link-scanning / URL rewriting | 100% click rate observed in simulation | High |
| Enforce MFA | Credential compromise after a click | Critical |
| External-sender banner | Internal impersonation (Scenario 3) | Medium |
| Recurring awareness training | Gap between knowing indicators and acting on them | Medium |
