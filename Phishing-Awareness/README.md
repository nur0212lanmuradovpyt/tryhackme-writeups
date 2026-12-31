# TryHackMe — Advent of Cyber 2026 (Day 3: Phishing Awareness)

- **Room:** `phishing-aoc2026-o2380uhfet`
- **Focus:** Social engineering, phishing red flags, link inspection, and inbox triage

---

## Key Terminology (Highlighted Terms)

- **Social Engineering:** Manipulating human psychology rather than exploiting technical software flaws to trick people into revealing sensitive data or performing unsafe actions.
- **AI (Artificial Intelligence):** Used by modern attackers to generate polished, personalized, and grammatically flawless phishing emails at scale, removing traditional "bad spelling" giveaways.
- **Phishing:** A fraudulent electronic message (typically email) disguised as a trusted source to steal credentials, money, or system access.
- **SOC (Security Operations Center):** The centralized team and facility responsible for monitoring, detecting, analyzing, and responding to cybersecurity incidents in real time.

---

## Task 2 — Why Phishing Works

### Summary
- Phishing relies on persuasion rather than hacking code or firewalls.
- Attackers combine three psychological levers: **Authority**, **Tempting Offer**, and **Urgency**.
- Typical phishing lifecycle: **Pick the target → Build the bait → Send it out → The hook → The payoff**.

### Questions & Answers
1. **Phishing tricks a person into acting rather than breaking into software. What is the general category of attack this makes it?**
   - **Answer:** `social engineering`
2. **The Wareville email pushes readers to act before the offer disappears. Which persuasion lever does that time pressure create?**
   - **Answer:** `urgency`
3. **The Google and Facebook fraud reached the staff who paid the invoices, never the security teams. Phishing therefore targets ______ rather than machines?**
   - **Answer:** `people`

---

## Task 3 — Reading the Red Flags

### Summary
- **Real Sender vs. Display Name:** Always expand and check the actual email address behind friendly labels (e.g., `TBFC HR`).
- **Lookalike Domains:** Watch out for subtle character swaps or extra words (e.g., `warevi1le.thm` using `1` or capital `I` instead of `l`, `wareville-hr.thm`, or `warevile.thm`).
- **Masked Links:** Hover over links on desktop (or long-press on mobile) to preview the real destination URL before clicking.
- **Urgency & Generic Greetings:** Treat pressure tactics and generic greetings (`"Dear Customer"`) as warning signs.
- **Second Channel Verification:** Verify unexpected, urgent requests using a separate, trusted communication method.

### Questions & Answers
1. **On a desktop, what action lets you preview a link's true destination without clicking it?**
   - **Answer:** `hover`
2. **An email's display name reads TBFC HR, but the real address ends in @warevi1le.thm with a capital I (`I`) where the lowercase l (`l`) should be used instead. What kind of deceptive domain is this?**
   - **Answer:** `lookalike domain`
3. **You get an unexpected, urgent request that claims to be from your employer. Before acting, you should confirm it through a separate, known-good route. What is this route called?**
   - **Answer:** `second channel`

---

## Task 4 — The Verdict (Wareville Inbox)

### Summary
- Triaged 11 simulated emails in the Wareville inbox by inspecting sender addresses, destination domains, urgency cues, and context.
- **Key Rule:** Verify the **source**, verify the **destination**, then verify the **request** — judge the sender and link, not just the tone or grammar.

### Questions & Answers
1. **What is the flag the Wareville inbox reveals once you clear the pass threshold?**
   - **Answer:** `THM{wareville_mcskidy_last_line_of_defense}`
