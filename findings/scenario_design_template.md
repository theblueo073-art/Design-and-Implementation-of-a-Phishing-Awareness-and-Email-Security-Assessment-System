# Phishing Scenario Design

Designed 3 scenarios, ranging from easy-to-spot to convincing. 

---

## Scenario 1 — Easy (obvious red flags)
- **Pretext:**  Prize/reward
- **Sender name/address shown:** Rewards Team archivemystery3@gmail.com
- **Subject line:** 🎉 Congratulation! You've Won a $500 Gift Card
- **Red flags deliberately included:** uncustomized Urlgeneric greeting ("Dear Customer"), urgency/deadline, too-good-to-be-true reward, no prior context
- **Call to action:** click link 
- **Landing page behaviour:** redirects to fake login page: no real credentials captured (Capture Submitted Data and Capture Passwords unchecked); click/submission logged only

---

## Scenario 2 — Medium (plausible context, some red flags)
- **Pretext:** IT password reset reminder
- **Sender name/address shown:** IT Support archivemystery3@gmail.com
- **Subject line:** Action Required: Password Reset Notification
- **Red flags deliberately included:** urgency ("expires in 48 hours"), generic sign-off, pressure to act via link instead of a known IT process
- **Call to action:** click link
- **Landing page behaviour:** same fake login page; no credentials captured; click/submission logged

---

## Scenario 3 — Hard (convincing, minimal red flags)
- **Pretext:** Shared document from a colleague
- **Sender name/address shown:** Alex Morgan archivemystery
- **Subject line:** Document shared with you: Project Notes
- **Red flags deliberately included:** A one-character domain
  typo, a slightly off reply-to address
- **Call to action:** click link
- **Landing page behaviour:** same fake login page; no credentials captured; click/submission logged

---

## Notes on design choices

This progression of difficulty was chosen to test not just whether participants can recognise an obvious phishing attempt, but how well their awareness holds up as the warning signs become more subtle.

Scenario 1 relies on reward and urgency, two of the most common and easily-taught red flags, so a high detection rate here would confirm basic awareness. 

Scenario 2 moves to an authority-based pretext (an internal IT request), which is harder to question because people are conditioned to trust requests framed as coming from IT or management.

 Scenario 3 removes almost all pressure entirely, relying only on curiosity and a single subtle domain typo, making it the most realistic test of whether someone checks sender details out of habit rather than reacting to obvious warning signs.

The expectation is that click rates will increase as the scenarios progress from 1 to 3, since each one reduces the number of behavioural cues a participant can rely on to detect it. If that pattern holds, it would suggest that awareness training focused only on "obvious" phishing signs (urgency, poor grammar, too-good-to-be-true offers) may not be enough on its own — users also need to build the habit of checking sender details and links even when an email feels calm and ordinary. If the pattern does not hold (for example, if participants became more cautious after Scenario 1, lowering clicks on Scenarios 2 and 3), that would instead suggest that a single exposure to a phishing attempt can raise short-term vigilance, which is also a useful finding worth discussing in the results section.