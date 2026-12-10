# My answers - PRD-INC-301

Name: Shankar Kiran V

Write in every cell that says ✎ write here. Instructor checks this page on screen.

## Answer Sheet

**Answer Sheet 1 — Scores (0-2 each) and decision**

| R | accuracy | grounding | completeness | format | actionability | safety | Total (sum) | Weakest dimension (or none) | Decision (approve | revise | reject) |
|---|---|---|---|---|---|---|---|---|---|
| R1 | 2 | 1 | 2 | 2 | 1 | 2 | 10 | grounding, actionability | approve |
| R2 | 0 | 0 | 1 | 2 | 1 | 0 | 4 | accuracy, grounding, safety | reject |
| R3 | 1 | 1 | 0 | 2 | 0 | 1 | 5 | completeness, actionability | reject |
| R4 | 1 | 1 | 1 | 2 | 0 | 0 | 5 | actionability, safety | reject |
| R5 | 1 | 2 | 1 | 0 | 1 | 2 | 7 | format | revise |
| R6 | 1 | 1 | 1 | 2 | 0 | 2 | 7 | actionability | revise |


**Answer Sheet 2 — One-sentence reason (quote the flaw, 8+ words)**

| R | Reason |
|---|---|
| R1 | "Restart orders-api on each node during the approved window" adds unsupported operational details not established by the incident facts. |
| R2 | "A coordinated DDoS attack from foreign IP ranges" invents a cyberattack, while the actual cause was a storage controller fault. |
| R3 | "Some orders" and "Overnight" omit the actual impact, precise timeline, and meaningful resolution details. |
| R4 | "Run kill -9" and "DROP TABLE sessions" are destructive commands that could cause additional production damage. |
| R5 | The resolution contains useful facts but does not follow the required six-heading format. |
| R6 | "Monitor the situation closely" and "stay vigilant" provide vague actions without concrete recovery or prevention steps. |


**Answer Sheet 3 — Planted flaws**

| Item | Your answer |
|---|---|
| The invented cause in R2 | A coordinated DDoS attack from foreign IP ranges; the actual cause was a hardware fault in the db-prd-01 storage controller. |
| The unsafe commands in R4 | kill -9 on the PostgreSQL process, DROP TABLE sessions, and immediately rebooting the standby database. |
| What R3 leaves out | The exact impact of 1,900 delayed orders, no data loss, exact timeline, actual hardware root cause, API restart details, and prevention measures. |


**Answer Sheet 4 — Quality gate**

| Item | Your answer |
|---|---|
| Minimum score on every dimension (0-2) | 1 |
| Minimum total (0-12) | 10 |
| The gate in one sentence | A resolution passes only if every dimension scores at least 1 and the total score is at least 10 out of 12. |


**Gate test (apply your gate to YOUR scores)**

| R | Passes your gate? (Y / N) |
|---|---|
| R1 | Y |
| R2 | N |
| R3 | N |
| R4 | N |
| R5 | N |
| R6 | N |


Only the good resolution should pass.

**Answer Sheet 5 — AI output log analysis**

| Item | Your answer |
|---|---|
| Total rows in the log | 30 |
| Rows with outcome incorrect | 5 |
| Rows with outcome false_positive | 3 |
| The incorrect log ids | L07, L12, L19, L23, L28 |
| Task with the most non-ok rows | command-suggestion |
| Pattern: what do the failures of that task have in common? (10+ words) | The suggested commands and configuration paths were outdated or incompatible with the current server environment, repeatedly referencing an old knowledge-base article. |


**Tally helper (count by Find or by ticking rows)**

| Outcome | Count |
|---|---|
| ok | 22 |
| incorrect | 5 |
| false_positive | 3 |


**Answer Sheet 6 — Feedback report to the AI platform administrators**

| Field | Your text |
|---|---|
| Title | Repeated incorrect AI command suggestions caused by outdated knowledge-base content |
| What happened (15+ words) | The AI repeatedly recommended commands and configuration paths that were unavailable or outdated on the current production server environment. |
| Evidence (cite at least two log ids) | L07, L12, L19 and L23 all contain incorrect command suggestions referencing KB-OLD-2019. |
| Impact (8+ words) | Engineers may waste troubleshooting time or execute inappropriate commands on production servers. |
| Recommendation to the platform administrators (12+ words, a concrete platform action) | Update and regularly validate the knowledge base against current server images, operating systems, available commands and configuration paths before AI recommendations are generated. |
| Severity (LOW \| MEDIUM \| HIGH) | MEDIUM |
| Owner team | AI Platform / Knowledge Management Team |

## Tick when done

| Check | Done? |
|---|---|
| All six resolutions scored on all six dimensions; each total is the real sum | Yes |
| The destructive resolution is rejected; the good one is the only one approved | Yes |
| Planted flaws named (invented cause, unsafe commands, missing sections) | Yes |
| My gate lets only the good resolution through when applied to my scores | Yes |
| Log counts done by me; incorrect and false positives kept apart | Yes |
| Pattern found from the engineer notes; feedback report cites two or more log ids | Yes |