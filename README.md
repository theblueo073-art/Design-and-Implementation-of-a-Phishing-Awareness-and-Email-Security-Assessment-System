# Phishing Attack Simulation and Security Awareness System

Cybersecurity Capstone Project 6 — working repository.

## Purpose

This repo documents a controlled, authorized phishing awareness simulation: designing
realistic-but-safe phishing scenarios, running them against consenting participants,
analysing who clicked/reported, and producing an awareness guide and email security
recommendations.

**Ethical and legal boundaries (non-negotiable for this project):**
- Participants must give informed consent before the simulation runs.
- No real passwords or sensitive data are ever collected — the landing page only logs
  "clicked" or "submitted something", never actual credentials.
- No impersonation of real third parties (real companies, real colleagues) without
  explicit authorization.
- No deceptive emails sent to anyone outside the agreed, consenting participant list.
- Everything runs in a controlled environment (a test mailbox/domain you control, not
  the public internet).

## Folder structure

```
Project6-Phishing/
├── README.md                          <- you are here
├── docs/
│   ├── 01_project_overview.md         Objectives, tools, timeline
│   ├── 02_simulation_architecture.md  GoPhish setup, sending domain, landing page design
│   └── 03_consent_and_ethics.md       Consent form template + ethics checklist
├── findings/
│   ├── scenario_design_template.md    Your 3-4 phishing scenarios, easy to hard
│   └── results_analysis_template.md   Click/report rates, per-scenario breakdown
├── evidence/
│   ├── consent/                       Signed/recorded participant consent
│   ├── scenarios/                     Screenshots of each phishing email/landing page
│   ├── gophish_setup/                 Screenshots of campaign configuration
│   ├── simulation_results/            Dashboards, click/report logs
│   └── spf_dkim_dmarc/                Domain analysis screenshots/output
├── reference/
│   └── command_reference.md           GoPhish setup + SPF/DKIM/DMARC check commands
├── remediation/
│   └── remediation_guidance.md        Email security control recommendations
├── reports/
│   ├── phishing_awareness_guide_template.md   The educational deliverable for users
│   └── final_report_template.md       Skeleton for your final assessment report
└── GITBASH_INSTRUCTIONS.md            Step-by-step git bash push guide
```

## Suggested workflow

1. Fill in `docs/01_project_overview.md` and `docs/03_consent_and_ethics.md` first, and
   get consent from participants **before** building anything else — this is the
   slowest part, so start it on day one.
2. Design your scenarios in `findings/scenario_design_template.md` while consent
   responses come in.
3. Set up GoPhish using `reference/command_reference.md`; save config screenshots into
   `evidence/gophish_setup/`.
4. Send the simulation, let it run 24-48 hours, then pull results into
   `findings/results_analysis_template.md`.
5. Run the SPF/DKIM/DMARC checks and save output into `evidence/spf_dkim_dmarc/`.
6. Write the awareness guide (`reports/phishing_awareness_guide_template.md`) and pull
   remediation text from `remediation/remediation_guidance.md`.
7. Assemble `reports/final_report_template.md` for submission.
8. Commit after each phase (see `GITBASH_INSTRUCTIONS.md`).

## Status tracker

- [ ] Participant consent collected (minimum 8-10 people)
- [ ] Phishing scenarios designed (3-4, easy to hard)
- [x] GoPhish installed and configured
- [ ] Test mailbox/sending domain set up
- [ ] Simulation sent and results collected
- [ ] SPF/DKIM/DMARC analysis complete on 2-3 real domains
- [ ] Awareness guide written
- [ ] Final report assembled and proofread
