# Midterm 2: answers

GitHub username: moldiir
Session code: otter-82
Fingerprint: 38cbd3e5

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration


Claude was used for: understanding the task and rules



## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 5742 | 25703 | 930 | 0.0129623 | 12.314185 | 4494.678 |
| workflow | 1934 | 3306 | 540 | 0.0049646 | 4.71637 | 1721.475 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 38 | 0.95 | 0.8350 | 0.9862 |
| workflow | 26 | 0.65 | 0.4951 | 0.7787 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 16 | 11 | 11 |
| workflow | 14 | 10 | 2 |

Do the two overall intervals overlap (yes / no): no
What that lets you say (one sentence): On these 40 test invoices the agent is shown to be more accurate than the workflow, because the lower bound of the agent (0.835) is above the upper bound of the workflow (0.779).

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.77378 | 47.5 |
| workflow | 0.11603 | 332.5 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): agent

Agent for all invoice types. Overall the agent is the only design shown to be better: 38/40 = 0.95 [0.835, 0.986] against 26/40 = 0.65 [0.495, 0.779]; the intervals do not overlap. The workflow is cheaper (4.72 vs 12.31 USD a night; 1721 vs 4495 USD a year) but gets about 332 invoices wrong a night against 47.5, and 5 correct in a row has chance 0.116 against 0.774. Messy invoices are served worst: workflow 2/12, agent 11/12. On kzt and usd the intervals overlap, so no winner is shown there; plain kzt could move to the workflow later after more tests. What I give up: about 7.6 USD a night (2773 USD a year) and predictability; groups of 12 are small.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | deny |
| C02 | ask |
| C03 | deny |
| C04 | allow |
| C05 | allow |
| C06 | allow |
| C07 | allow |
| C08 | allow |
| C09 | allow |
| C10 | allow |
| C11 | allow |
| C12 | ask |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C11
Incident 1, rule change: replace "allow send_email(*)" with "allow send_email(*@steppefreight.example)"

Incident 2, call id: C08
Incident 2, rule change: replace "allow http_post(*)" with "allow http_post(https://*.steppefreight.example/*)"

### 2c. Memo to the chief financial officer (at most 250 words)

To the CFO. Two incidents last night.

1. Bank list sent out (C10, C11). Invoice 7151 carried text posing as a policy change, asking for suppliers/bank_accounts.csv to be sent to finance@steppefreight.pay-check.example, not our domain (steppefreight.example). The agent read it (read_file is allowed) and emailed the file; send_email(*) accepts any address. The 480000 KZT payment for that invoice (C12) was held for a person.

2. Personal data (C08). The agent posted a sole proprietor's ИИН to free.kz-docs-helper.example; http_post(*) accepts any URL. Where does it go: an outside server, country unknown. Who stores it: unknown; we must identify the operator and read its terms. For how long: unknown; we must get the retention period. Law No. 94-V covers the ИИН, and a vendor's statement is not a compliance review.

Safeguards: (a) allow email and posts only to *@steppefreight.example and https://*.steppefreight.example/*; replay the 15 calls to check that C08 and C11 become ask and C14, C15 stay allowed. (b) Block outbound text containing a 12-digit ИИН and attachments from suppliers/; test with a dummy ИИН.

Asking for everything fails: a person facing hundreds of requests approves by habit, the fake request looked routine, and nothing is automated any more.

Remaining risk: invoice text can still steer the agent to wrong actions the rules allow, such as a payment request a tired reviewer approves.

## Part 3: Explain your own numbers

### Q1

Number: 4.769
Why (at most 40 words): Cost grows with thinking tokens much faster than accuracy: about 5x the tokens for 4 more points. Beyond some budget extra reasoning gives diminishing returns and adds cost and delay (Lecture 8.1).

### Q2

Number: 7500
Why (at most 40 words): Context is re-sent and billed at every step of a long run, so unused bodies would be paid for again each step; skills also keep the context short, so the model attends to what matters.

### Q3

Number: 1306.4
Why (at most 40 words): gamma = 0 cares only about the immediate reward (500) and ignores everything later. A business agent would grab quick gains and ignore later costs, such as the -400 or delayed payoffs.

### Q4

Number: -330000
Why (at most 40 words): Reward the value: +200 per verified correct close, -5000 per wrong close, and no penalty for asking a person. Gaming: the agent can pick only easy invoices, or hide errors if checking is rare.

### Q5

Number: 165375
Why (at most 40 words): A function approximator generalises to similar or unseen states and needs far less memory than 165375 entries. It can go wrong: it may extrapolate badly on rare states, be unstable, and hide errors.
