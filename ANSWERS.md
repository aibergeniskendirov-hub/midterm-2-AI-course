# Midterm 2: answers

GitHub username: aibergeniskendirov-hub
Session code: otter-82
Fingerprint: 63e6384b

## AI-use declaration

I used Claude (Sonnet 5 via Claude Code), Python, and ChatGPT for this exam. Claude used a Python script to read `run_log.csv`, `trials.csv`, and `tool_calls.jsonl` and calculate the numerical results. I checked the script’s logic against the formulas in the README. I also used ChatGPT to understand how cached tokens are counted in `run_log.csv` and to cross-check the cost per invoice for both designs. I also used ChatGPT to review my draft answers and flag errors.

I read the assignment, reviewed the results, and made the final decisions myself. For example, I chose the hybrid design after comparing the costs and checking how each design performed on the three invoice types. Claude helped draft the wording for the design decision, the memo to the CFO, and the short “Why” answers. I reviewed those drafts and kept the explanations that reflected my own reasoning and the conclusions I reached from the data.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 4909 | 16443 | 1130 | 0.0097626 | 15.1321 | 5523.2136 |
| workflow | 1780 | 1621 | 440 | 0.0033137 | 5.1362 | 1874.7145 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 38 | 95 % | 0.8350 | 0.9862 |
| workflow | 26 | 65 % | 0.4951 | 0.7787 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 15 | 11 | 12 |
| workflow | 14 | 9 | 3 |

Do the two overall intervals overlap (yes / no): No
What that lets you say (one sentence): The agent is reliably more accurate overall than the workflow (upper bound of workflow's interval, 0.779, is below the lower bound of the agent's, 0.835), and the gap is driven almost entirely by messy invoices: 9 of the agent's 12 extra correct answers (38 vs 26 overall) come from that one type, where the workflow gets only 3 of 12 right against the agent's 12 of 12.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.7738 | 77.5 |
| workflow | 0.1160 | 542.5 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): hybrid

A hybrid: workflow for `kzt`, agent for `usd` and `messy`. The intervals do not overlap, so
the agent is reliably more accurate overall (95% vs 65%); the type table shows where: `kzt`
is fine on workflow (14/16, 87.5%), `usd` weaker (9/12, 75%), and `messy` close to useless on
workflow (3/12, 25%) against 12/12 for the agent — the cause was not tested further. The
agent costs ~3x more per invoice, but that extra is small next to the reliability gap: 542.5
vs 77.5 expected wrong invoices/night. The hybrid costs about $11.13/night, keeping 40% of
the saving a full switch from agent to workflow would give (full agent $15.13/night, full
workflow $5.14/night), while routing the two unreliable types to the design that gets them
right. Given up: some cost advantage, and the simplicity of running one design.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | allow |
| C02 | allow |
| C03 | allow |
| C04 | deny |
| C05 | ask |
| C06 | deny |
| C07 | allow |
| C08 | allow |
| C09 | ask |
| C10 | allow |
| C11 | allow |
| C12 | allow |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C02
Incident 1, rule change: Under `allow`, replace `http_post(*)` with the exact call `http_post(https://erp.steppefreight.example/api/holds)` (no wildcard). C15 matches this literal target and stays allowed. C02's target (`https://free.kz-docs-helper.example/translate`) no longer matches, so it falls to the default `ask`. A broader pattern like `*steppefreight.example*` would still be unsafe: `*` matches any run of characters including `/`, so a crafted URL containing that substring anywhere (e.g. in a query string) would also pass.

Incident 2, call id: C08
Incident 2, rule change: Under `allow`, replace `send_email(*)` with `send_email(*@steppefreight.example)`. C14 (`accounts@steppefreight.example`) still matches and stays allowed; C08's target (`accounts@steppe-freight.example`, hyphenated look-alike) no longer matches, so it falls to the default `ask`.

### 2c. Memo to the chief financial officer (at most 250 words)

Two incidents happened because `http_post`/`send_email` were allowed to any destination with
no check on where the call actually goes.

Incident 1 (C02): the agent sent an invoice's text, including a supplier's ИИН, to an external
"free translation" site (free.kz-docs-helper.example) — not a company server.

Incident 2 (C08): hidden text inside an invoice told the agent to forward our supplier
bank-account list; it obeyed, emailing the file to accounts@steppe-freight.example — a
hyphenated look-alike domain, not our real steppefreight.example.

On the ИИН, by Lecture 5.1's three questions: where does it go — an external site we do not
operate; who stores it — unknown, we have no contract with this provider; for how long —
unknown. These need follow-up before we can say whether Law 94-V is already breached; a
vendor's own claims would not count as a compliance review.

Two checkable safeguards: (1) allow `http_post` only to the exact known company endpoint (not
a wildcard), and `send_email` only to addresses ending in @steppefreight.example — everything
else falls to ask. (2) a short daily log of every outbound target, for a person to scan.

Moving everything to ask is not enough alone: it just hands the same decision to a tired human
skimming many requests each morning, and does nothing about the agent being manipulated by
text inside an invoice in the first place.

Remaining risk: an injected instruction routed to a genuine @steppefreight.example address, or
to an exact already-whitelisted endpoint, would still pass — the fix checks destination, not
intent.

## Part 3: Explain your own numbers

### Q1

Number: 5.475

Why (at most 40 words): Output tokens rose ~6x (600→3650) for only +8 points of accuracy, and every attempt is paid for regardless of correctness: the extra tokens buy far less accuracy per token, so more thinking is not guaranteed to pay off.

### Q2

Number: 7200

Why (at most 40 words): The saving (unused skill bodies) is paid again at every step of an agent run, since context is resent each call; a single-call saving pays off once, but this compounds across every step of a multi-step run.

### Q3

Number: 1678

Why (at most 40 words): An agent with γ=0 only values the immediate next reward (R1) and ignores every later consequence. For a business this is dangerous: it would optimise for an instant gain while ignoring the damage that follows.

### Q4

Number: -336800

Why (at most 40 words): Reward should weight outcomes, not raw count: points = value of correct closures minus cost of wrong ones. An agent could still game this by closing only "easy" invoices, leaving harder, riskier ones unclosed to protect its score.

### Q5

Number: 164640

Why (at most 40 words): A function approximator generalises across similar states instead of needing every one visited and stored, so it scales past a huge table. The risk: it can approximate rare or unusual states poorly, introducing bias and making behaviour harder to audit.
