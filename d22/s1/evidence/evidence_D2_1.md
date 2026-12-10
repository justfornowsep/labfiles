## My answers - PRD-INC-201

Name: Shankar Kiran V

### Answer Sheet

**Answer Sheet 1 — Missing components (choose from: instruction, context, constraints, examples, outputFormat, verification)**

| Prompt | Missing components |
|--------|-------------------|
| W1 | context, constraints, examples, outputFormat, verification |
| W2 | constraints, examples, verification |
| W3 | context, examples, verification |
| W4 | constraints, outputFormat, verification |
| W5 | context, constraints, examples |

**Answer Sheet 2 — Break W2 into the six components (write MISSING where it has none)**

| Component | The words of W2 that act as this component |
|-----------|--------------------------------------------|
| instruction | Summarize |
| context | User asra.k cannot open the payroll portal. Error 403 appeared after her group change on Monday. HR payroll closes Friday. |
| constraints | MISSING |
| examples | MISSING |
| outputFormat | In three bullets |
| verification | MISSING |

**Answer Sheet 3 — Why each component matters (one sentence: what goes wrong in an operations answer when it is missing?)**

| Component | What goes wrong when it is missing |
|-----------|------------------------------------|
| instruction | Without clear instructions, AI may generate irrelevant or generic responses instead of addressing the actual problem. |
| context | Without sufficient context, AI may assume incorrect system details and provide solutions that do not match the incident. |
| constraints | Without constraints, AI may recommend unsafe actions or provide unnecessary information. |
| examples | Without examples, AI may misunderstand the expected response style and produce inconsistent results. |
| outputFormat | Without a specified output format, AI responses may be unstructured and difficult to analyze. |
| verification | Without verification, AI may present assumptions as confirmed facts without supporting evidence. |

**Answer Sheet 4 — CRISP rewrites (five labelled lines each: Context / Role / Instruction / Specifics / Proof)**

**Rewrite of W1 (use case file 2101)**

Context: The orders-api application on app-prd-02 has returned HTTP 500 errors since 10:15. The /var/log volume is 100% full. The last deployment occurred at 09:50, and the on-call engineer is Dev Patel.

Role: Act as a senior Site Reliability Engineer responsible for production troubleshooting.

Instruction: Identify the most likely cause of the HTTP 500 errors and recommend three initial troubleshooting actions.

Specifics: Provide numbered troubleshooting steps, distinguish read-only checks from actions requiring approval, and avoid destructive production commands.

Proof: Support each recommendation using the incident facts, identify assumptions, and state when the root cause cannot be confirmed.

**Rewrite of W2 (use case file 2102)**

Context: User asra.k cannot access the payroll portal. HTTP 403 appeared after her group change on Monday. HR payroll closes Friday.

Role: Act as an experienced IT service desk analyst responsible for access-related incidents.

Instruction: Summarize the ticket for the service desk team lead.

Specifics: Provide exactly three bullet points covering the affected user, access error, possible trigger, and business deadline. Use only the supplied ticket information.

Proof: Support the summary using the ticket facts and identify any missing or unverified information.

**Rewrite of W3 (use case file 2103)**

Context: The nginx logs show upstream timeout errors at 11:02:14 and 11:02:19 while accessing http://10.0.4.12:8080/api/orders. The application log shows that the /api/orders request took 30012 milliseconds at 11:02:21.

Role: Act as a senior production support engineer specializing in application log investigation.

Instruction: Analyze the supplied log entries and identify the observed errors and their possible causes.

Specifics: Present the findings in a table containing timestamp, component, error, and explanation. Use only the supplied log information.

Proof: Reference the relevant log timestamps, distinguish confirmed observations from possible causes, and state when the root cause is uncertain.

**Rewrite of W4 (use case file 2104)**

Context: The nightly backup on db-prd-01 failed with exit code 12. The backup window is 01:00 to 03:00, and the previous 14 backup executions succeeded.

Role: Act as an experienced IT service desk analyst responsible for incident priority classification.

Instruction: Classify the backup failure ticket as P1, P2, P3, or P4.

Specifics: Provide one priority label and one sentence explaining the classification using the organizational priority matrix. Example: A website unavailable to everyone may be classified as P1.

Proof: Justify the classification using the backup failure details and state if the priority cannot be confirmed without the organization's priority matrix.

**Rewrite of W5 (use case file 2105)**

Context: The payment service was degraded from 14:10 to 14:40, affecting approximately 30% of customers attempting card payments. A faulty release caused the incident. Rollback occurred at 14:35, monitoring confirmed recovery at 14:40, and no data loss occurred. The next update is scheduled for 16:00.

Role: Act as an incident communications manager responsible for customer-facing updates.

Instruction: Prepare a professional customer communication explaining the payment service incident and its resolution.

Specifics: Write a short email under 120 words covering the incident duration, customer impact, resolution, and next update time. Avoid unnecessary technical terminology.

Proof: Use only confirmed incident facts, avoid unsupported claims, and clearly identify any uncertain information.

**Answer Sheet 5 — Use-case CRISP prompts (five labelled lines each)**

**Ticket analysis (ticket, priority)**

Context: An IT support ticket contains an issue description, affected service, and reported business impact. The service desk uses priorities P1-P4.

Role: Act as a senior IT service desk analyst responsible for ticket classification.

Instruction: Analyze the supplied ticket and determine the appropriate priority and incident category.

Specifics: Present the results in a table containing priority, category, and a one-sentence justification. Use only the ticket information.

Proof: Reference the ticket facts supporting the classification and identify missing information or uncertain conclusions.

**Log investigation (log, error)**

Context: Production application logs contain timestamps, application errors, and system events requiring investigation.

Role: Act as a production support engineer specializing in application troubleshooting.

Instruction: Analyze the supplied logs, identify the first observed error, and explain its possible cause.

Specifics: Provide a chronological timeline of errors, a brief explanation, and one recommended next troubleshooting check.

Proof: Cite the relevant log timestamps, distinguish confirmed errors from assumptions, and identify anything that cannot be verified.

**Incident response (incident, mitigation / status update / rollback)**

Context: A production incident has affected application availability and requires investigation, mitigation, and service restoration.

Role: Act as an incident commander responsible for coordinating production incident response.

Instruction: Recommend mitigation actions, a rollback option, and a stakeholder status update.

Specifics: Provide numbered recovery steps, responsible roles, and a three-sentence stakeholder update. Avoid destructive actions without approval.

Proof: Support recommendations using incident evidence, identify assumptions, and state when additional verification is required.

**Answer Sheet 6 — Copilot comparison (weak W1 vs your CRISP rewrite of W1)**

| Item | Your answer |
|------|-------------|
| 2-3 lines of Copilot's answer to the weak prompt | Example: Check whether the server is running and verify network connectivity. Review system logs for errors and restart affected services if necessary. Contact the system administrator if the issue continues. |
| Weak score (1-5) | Example: 2/5 |
| 2-3 lines of Copilot's answer to your CRISP rewrite | Example: The /var/log volume being 100% full is a likely contributor to the HTTP 500 errors. Verify disk usage, review application errors, and examine recent deployment changes. Coordinate with the on-call engineer before making production modifications. |
| CRISP score (1-5) | Example: 4/5 |
| Which CRISP parts made the answer better? (12+ words) | Context provided specific incident details, Role established the troubleshooting perspective, Instruction clarified the task, Specifics improved the response structure, and Proof encouraged evidence-based recommendations. |

### Tick when done

| Check | Done? |
|-------|-------|
| Missing components listed for all five prompts, including W3 (no log supplied) and W5 ('be careful' is not a constraint) | ☑ |
| W2 broken into six components with MISSING where absent | ☑ |
| Importance written for all six components | ☑ |
| Every rewrite has five lines that start with Context:, Role:, Instruction:, Specifics:, Proof: | ☑ |
| Every rewrite uses 2+ facts from the matching case file; Proof asks for evidence or 'unsure' | ☑ |
| Three use-case prompts written | ☑ |
| CRISP score is higher than the weak score and both scores are honest | ☑ |