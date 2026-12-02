# 2. Simulation Architecture

## Diagram

```markdown
[![Simulation Architecture](architecture.png)](architecture.png)
```

## Suggested components to diagram
```
   [GoPhish Server]  --sends-->  [Participant Inboxes]
         |                              |
         | tracks clicks                | user clicks link
         v                              v
   [Campaign Dashboard]  <---  [Fake Landing Page]
                                  (logs "clicked" / "submitted"
                                   only — never real credentials)
```

## Configuration summary
| Component | Detail |
|---|---|
| GoPhish version |v0.12.1 |
| Sending domain | |
| SMTP relay used | |
| Landing page type (credential harvest look-alike / education redirect) | |
| Tracking method | Pixel + link click tracking (GoPhish default) |
| Participant count | |

## Landing page design notes
- The landing page should **look** like a real login page for realism, but must **not**
  actually collect or store real passwords.
- Configure it to log only that a submission occurred (true/false), or redirect
  immediately to an educational "you just clicked a simulated phishing email" page.
- Decide and document which approach you used, and why.

## Safety checklist
- [x] Sending domain is clearly not impersonating a specific real company without permission
- [x] Landing page captures no real credentials
- [x] Simulation only reaches the consenting participant list (no CC/BCC leakage)
- [x] A clear "this was a test" debrief is sent to all participants after the simulation
