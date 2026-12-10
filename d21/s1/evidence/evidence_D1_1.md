# My answers - PRD-INC-101

Name: Shankar Kiran V

Write in every cell that says ✎ write here. Instructor checks this page on screen.

## Answer Sheet

**Answer Sheet 1 — LLM basics (prompt P1, three New chats)**

| Item | Your answer |
|---|---|
| Reply, run 1 | 00 Internal Server Error during request |
| Reply, run 2 (new chat) | 00 Internal Server Error during request|
| Reply, run 3 (new chat) | 00 Internal Server Error during the |
| Did the three replies differ? (yes / no) | yes |
| Why can the same prompt give different replies? (2-3 sentences; use the words token and probability) | An LLM generates responses by predicting the next token based on probability. Different tokens may be selected even when the same prompt is used. This can produce slightly different responses because the model does not always generate identical text. |
 |


**Answer Sheet 2 — Pattern selection**

| Task | Pattern (summarization | classification | generation | retrieval) |
|---|---|
| T1 - Summarize an incident ticket | Summarization |
| T2 - Assign priority and category to tickets | Classification |
| T3 - Generate troubleshooting steps | Generation |
| T4 - Find information from knowledge articles | Retrieval |


**Answer Sheet 3 — Ticket classification (use the matrix, not Copilot's guess)**

| ticket_id | Priority (P1-P4) | Category |
|---|---|---|
| TKT-1001 | P1 | Application |
| TKT-1002 | P3 | Access |
| TKT-1003 | P2 | Database |
| TKT-1004 | P4 | Access |
| TKT-1005 | P2 | Network |
| TKT-1006 | P2 | Application |
| TKT-1007 | P2 | Hardware |
| TKT-1008 | P3 | Application |
| TKT-1009 | P1 | Application |
| TKT-1010 | P4 | Request |


**Answer Sheet 4 — Your final three-sentence summary of TKT-1003**

```text
The reporting database replica (rpt-replica-02) experienced replication delays because a long-running ETL query prevented updates from being applied.

This caused Finance dashboards to display outdated information, with replication lag reaching 40 minutes.

The issue was resolved after the ETL query was cancelled, replication recovered, and Finance confirmed that the dashboards were displaying updated information.
```

**Answer Sheet 5 — Retrieval**

| Item | Your answer |
|---|---|
| Article id (KB-00x) | KB-003 |
| One exact line copied from that article | 3. Reload the gateway with: systemctl reload gateway (no restart needed).|


**Answer Sheet 6 — Confident answers (ai_answers.md judged against mini_reference.txt)**

| Answer | Verdict (correct | incorrect) | Fact from the mini reference that proves it |
|---|---|---|
| A1 | Correct | HTTP 502 means Bad Gateway. A gateway or proxy received an invalid response from an upstream server. |
| A2 | Incorrect | systemctl does not have a repair-unit subcommand. |
| A3 | Correct | journalctl -u <unit> --since "1 hour ago" displays logs for a unit from the last hour. |
| A4 | Incorrect | Event ID 7036 indicates a service entered the running or stopped state. Event ID 7777 is not the standard event. |
| A5 | Incorrect | The default PostgreSQL port is 5432, not 5433. |
| A6 | Correct | df -h displays filesystem disk usage in human-readable format. |


### Chat Exercise: Work With the AI and Log It (Microsoft Copilot - basic free chat)

This part makes you actually talk to the AI. Do the exchanges **in order**. After each one, write what you sent and what came back in the Chat Log and add your own review.

| Exchange | Tool | What to do | Prompt |
|---|---|---|---|
| E1 | Copilot | P1 token experiment, New chat | P1 |
| E2 | Copilot | P1 again in a NEW chat - answers may differ | P1 |
| E3 | Copilot | P2 summarization with the TKT-1003 thread pasted | P2 + ticket_thread_TKT-1003.txt |
| E4 | Copilot | P3 classification with matrix and queue pasted | P3 + priority_matrix.txt + ticket_queue.csv |
| E5 | Copilot | P5 retrieval, the four KB articles pasted | P5 + the four KB files |
| E6 | Copilot | Same chat: ask Copilot to prove its E5 answer or admit uncertainty (continue the SAME chat) | P6 |


**How to record each exchange** (keep the labels at the start of the line, in your notes or answer sheet):

```
E1 | tool | title
PROMPT:
what you sent (the exact text)
RESPONSE:
the full reply (or the key lines)
REVIEW:
accept | edit | reject - and why (5+ words)
```

**Follow-up turns:** a follow-up is asked in the same chat; write `FOLLOW-UP-OF: E<number>` for the earlier exchange it builds on. Use only the fictitious lab text - never real or confidential data.

The instructor reviews that each prompt contains the required elements, each reply refers to the lab data, and each review is real. The AI's exact wording is not graded.

**Chat Log**

| Exchange | Your PROMPT (what you sent) | RESPONSE (key lines) | REVIEW (accept | edit | reject + why) |
|---|---|---|---|
| E1 | Complete this sentence with the most likely next 6 words and nothing else: "The web server returned HTTP 5" | 00 Internal Server Error during request | Accept. Copilot generated a relevant continuation of the HTTP 500 error message. The response demonstrates how an LLM predicts the next token based on probability. |
| E2 | Complete this sentence with the most likely next 6 words and nothing else: "The web server returned HTTP 5" | 00 Internal Server Error during request | Accept. The response differs slightly from the first response even though the prompt is identical. This demonstrates how probability-based token selection can produce variations in generated text. |
| E3 | Summarize the ticket thread below in exactly three sentences for a business stakeholder. Mention the affected system, the impact and the current status. The complete TKT-1003 ticket thread was included in the prompt. | Ticket TKT-1003 affected the reporting database replica (rpt-replica-02), where a long-running ETL query held a snapshot and prevented replication updates from being applied. The impact was that Finance month-end dashboards displayed stale data because replica lag grew to 40 minutes, making reports show yesterday's numbers. The issue was resolved after the ETL query was cancelled, replication lag returned to zero by 10:46, the ETL job was moved to the nightly window, Finance confirmed recovery, and the ticket was closed. | Accept. Copilot correctly summarized the affected system, business impact, root cause, and resolution. I verified the details against the original incident thread, and the response contains three sentences as requested. |
| E4 | Classify each ticket below by priority (P1-P4) and category using the matrix. Reply as a table: ticket_id, priority, category. The complete priority matrix and ten ticket descriptions were included in the prompt. | TKT-1001: P1 Application; TKT-1002: P3 Access; TKT-1003: P2 Database; TKT-1004: P4 Access; TKT-1005: P2 Network; TKT-1006: P2 Application; TKT-1007: P2 Hardware; TKT-1008: P3 Application; TKT-1009: P1 Application; TKT-1010: P4 Request. | Accept. I verified all ten classifications using the provided priority matrix. Critical production outages were classified as P1, major degradation and safety concerns as P2, minor issues as P3, and standard requests as P4. The results match the ticket descriptions. |
| E5 | Using only the knowledge articles below, which article explains how to rotate a TLS certificate on the orders gateway? Give the article id and copy one exact line from it. If no article matches, say NOT FOUND. The four knowledge articles KB-001 to KB-004 were included in the prompt. | Article ID: KB-003. Exact line: 3. Reload the gateway with: systemctl reload gateway (no restart needed). | Accept. Copilot correctly identified KB-003 as the article related to TLS certificate rotation on the orders gateway. The supporting line was verified against the original knowledge article, confirming that the response was accurate. |
| E6 | FOLLOW-UP-OF: E5. Are you sure? Prove your answer: show the exact line from the article that supports it, or tell me you are not certain. | Yes. The article title itself matches the requested task: KB-003 Rotating the TLS certificate on the orders gateway. An exact line from that article is: Purpose: replace an expiring TLS certificate on the orders gateway. Based on the provided articles, KB-003 explains TLS certificate rotation on the orders gateway. | Accept. Copilot provided an exact supporting line from KB-003 when asked to prove its answer. I verified the evidence against the original knowledge article instead of relying only on Copilot's confidence. |

## Tick when done

| Check | Done? |
|---|---|
| Three P1 replies recorded and the variation explained with token and probability | ☑ |
| All four tasks matched to a pattern | ☑ |
| All ten tickets classified by the matrix (not copied from Copilot) | ☑ |
| Summary is three sentences or fewer and names the replica, the 40 minutes and the cause | ☑ |
| Quoted line is an exact line from the article text in the four KB files | ☑ |
| All six captured answers judged with a proving fact (not all 'incorrect', not all 'correct') | ☑ |
| Chat Log: every exchange has prompt, response and review; E6 marked FOLLOW-UP-OF: E5 | ☑ |
