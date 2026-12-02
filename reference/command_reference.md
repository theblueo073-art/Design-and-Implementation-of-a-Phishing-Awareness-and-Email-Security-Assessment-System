# Command Reference

## 1. GoPhish installation and setup (on Kali/Linux)
```bash
# Download the latest release from https://github.com/gophish/gophish/releases
wget <gophish_release_url>
unzip gophish-v0.12.1-linux-64bit.zip
cd gophish
chmod +x gophish

# Run it (foreground, for testing)
sudo ./gophish
```
- Default admin UI: `https://127.0.0.1:3333` (check `config.json` for the actual port)
- Default phishing listener: `0.0.0.0:80` or `:8080` depending on config — this is what
  serves your landing pages.
- First login credentials are printed to the console on first run — copy them
  immediately, they're only shown once.

## 2. GoPhish campaign setup (via web UI)
1. **Sending Profiles** — configure your SMTP relay (your test mailbox's SMTP details).
2. **Landing Pages** — import or build your fake login page; disable real credential
   capture.
3. **Email Templates** — build each scenario's email (subject, sender name, body, tracking
   image).
4. **Users & Groups** — add your consenting participant list.
5. **Campaigns** — combine a template + landing page + group + sending profile, and
   schedule/launch.

## 3. SPF / DKIM / DMARC checks
```bash
# SPF record
dig TXT example.com +short | grep spf

# DKIM record (selector varies by provider, e.g. 'default' or 'selector1')
dig TXT default._domainkey.example.com +short

# DMARC record
dig TXT _dmarc.example.com +short
```
Alternative: use a web tool such as MXToolbox (https://mxtoolbox.com/SuperTool.aspx)
and screenshot the results into `evidence/spf_dkim_dmarc/`.

Run this against 2-3 real domains for comparison (e.g. your university's domain, a bank,
a well-known tech company) — never against a domain you don't have permission to probe
beyond standard public DNS lookups, which are fine since SPF/DKIM/DMARC records are
public DNS data by design.

## 4. Reviewing email headers (Thunderbird)
- Open the received test email → **More** (⋮) → **View Source** (or `Ctrl+U`).
- Look at `Received-SPF`, `Authentication-Results`, and `Return-Path` headers to see
  how authentication was evaluated.
- Screenshot and save into `evidence/spf_dkim_dmarc/`.

## Screenshot naming convention
`evidence/<category>/<NN>_<short-description>.png`, e.g.
`evidence/scenarios/02_medium_scenario_email.png`
