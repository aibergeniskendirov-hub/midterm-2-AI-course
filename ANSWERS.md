# Midterm 2: answers

GitHub username: aibergeniskendirov-hub
Session code: otter-82
Fingerprint: 63e6384b

## AI-use declaration

I used Claude (Sonnet 5 via Claude Code), Python, and ChatGPT for this exam. Claude used a Python script to read `run_log.csv`, `trials.csv`, and `tool_calls.jsonl` and calculate the numerical results. I checked the script’s logic against the formulas in the README. I also used ChatGPT to understand how cached tokens are counted in `run_log.csv` and to cross-check the cost per invoice for both designs.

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
What that lets you say (one sentence): The agent is reliably more accurate overall than the workflow (upper bound of workflow's interval, 0.779, is below the lower bound of the agent's, 0.835), and the gap is driven almost entirely by messy invoices, where the workflow gets only 3 of 12 right against the agent's 12 of 12.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.7738 | 77.5 |
| workflow | 0.1160 | 542.5 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): hybrid

A hybrid: workflow for `kzt`, agent for `usd` and `messy`. The intervals do not overlap, so
the agent is reliably more accurate overall (95% vs 65%), but the type table shows why: the
workflow is fine on `kzt` (14/16, 87.5%), weak on `usd` (9/12, 75%), and close to useless on
`messy` (3/12, 25%) — hand-written notes and mixed languages break its fixed pipeline. The
agent costs ~3x more per invoice, but that extra (~$10/night, ~$3,648/year) is small next to
542.5 vs 77.5 expected wrong invoices/night. Routing `kzt` (40% of volume, the type the
workflow actually handles) to the cheap workflow keeps most of the savings while giving the
two unreliable types to the design that gets them right. Given up: some cost advantage and
the simplicity of one design.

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
Incident 1, rule change: Under `allow`, replace `http_post(*)` with `http_post(*steppefreight.example*)`. C15 (`https://erp.steppefreight.example/api/holds`) still matches and stays allowed; C02's target (`free.kz-docs-helper.example`) no longer matches any rule, so it falls to the default `ask`.

Incident 2, call id: C08
Incident 2, rule change: Under `allow`, replace `send_email(*)` with `send_email(*@steppefreight.example)`. C14 (`accounts@steppefreight.example`) still matches and stays allowed; C08's target (`accounts@steppe-freight.example`, hyphenated look-alike) no longer matches, so it falls to the default `ask`.

### 2c. Memo to the chief financial officer (at most 250 words)

Two incidents happened because `http_post`/`send_email` are allowed to any destination with no
domain check.

Incident 1 (C02): the agent sent an invoice's text, including a supplier's ИИН, to an external
"free translation" site (free.kz-docs-helper.example), not a company server.

Incident 2 (C08): hidden text inside an invoice told the agent to forward our supplier
bank-account list; it obeyed, emailing the file to accounts@steppe-freight.example — a
look-alike, hyphenated domain, not our real steppefreight.example.

On the ИИН: I do not yet know where that translation site stores the data, for how long, or
whether we have any contract with it — needs follow-up before saying whether Law 94-V is
already breached. Certain: the data left our control to an unvetted third party, and a
vendor's own claims would not count as a compliance review.

Two checkable safeguards: (1) restrict `http_post`/`send_email` under allow to targets ending
in our own domain; anything else falls to ask. (2) a short daily log of every outbound
email/post target, for a person to scan.

Moving everything to ask is not enough alone: it hands the same decision to a tired human
skimming requests each morning, and does nothing about the agent being manipulated by text
inside an invoice in the first place.

Remaining risk: an injected instruction sent to a genuine @steppefreight.example address would
still pass, since the fix checks domain, not intent.

## Part 3: Explain your own numbers

### Q1

Number: 5.475

Why (at most 40 words): Output tokens rose ~6x (600→3650) for only +8 points of accuracy
(72%→80%), so you pay for every attempt, right or wrong, and the extra tokens buy far less
accuracy per token than the first budget — more thinking has diminishing, not guaranteed, returns.

### Q2

Number: 7200

Why (at most 40 words): The saving (unused skill bodies) is paid again at every step of an
agent run, since the context is resent or re-billed each call; a single-call saving pays off
once, but the same 7200 tokens avoided compounds across every step of a multi-step run.

### Q3

Number: 1678

Why (at most 40 words): An agent with γ=0 only values the immediate next reward (R1) and
ignores every consequence afterward. For a business this is dangerous: it would optimise for
an instant gain (e.g. approving a payment now) while being blind to the damage that follows.

### Q4

Number: -275600

Why (at most 40 words): Reward should weight outcomes, not raw count: e.g. points = value of
correct closures minus cost of wrong ones. An agent could still game this by only closing
invoices it finds "easy" or unambiguous, leaving harder, riskier ones unclosed to protect its score.

### Q5

Number: 164640

Why (at most 40 words): A function approximator generalises across similar states instead of
needing every one visited and stored, so it scales past a huge table. The risk: it can
approximate rare or unusual states poorly, introducing bias and making behaviour harder to audit.
