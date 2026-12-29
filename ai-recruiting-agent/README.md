# 🧑‍💼 AI Recruiting Agent

An n8n workflow that reads a CV, compares it with the job requirements using AI, and shows the recruiter real quotes from the CV as evidence. A person always makes the final decision.

> **Demo project.** The recruiting agency, the jobs and the candidates are fictional.

![Workflow overview](images/01-workflow-overview.png)

## Demo

▶️ [Watch the demo](https://drive.google.com/file/d/1--KJpbiSTHD3T4UXHkEHQrgRXcqTzfbH/view?usp=sharing)

## The problem

Recruiters open CVs one by one, copy the data by hand and compare each candidate from memory. Many AI tools only return a score, so nobody can check where that score comes from or whether the AI invented something.

## The solution

The recruiter chooses the position and uploads the PDF. The workflow takes it from there:

1. **Receive the CV:** keeps the original PDF and extracts the text.
2. **Read and hide personal data:** reads the name and email, then hides them for the evaluation.
3. **Job and duplicates:** gets the job requirements from Airtable and checks if the person already applied for the same job.
4. **AI compares, code verifies:** Gemini looks for evidence of each requirement. JavaScript checks that every quote exists in the CV and calculates the score.
5. **A person decides:** the recruiter gets the result in Slack with a link to the full CV, and chooses a decision and a reason. Airtable is updated and an email draft is prepared in Gmail.

## Workflow

| Step | Nodes | What they do |
|---|---|---|
| 1. Receive the CV | Upload CV, Config, Prepare File, Keep Original CV, Extract CV Text, Check PDF Text, CV Readable? | Get the PDF, keep the original file and check that it has readable text |
| Scanned PDF | Save for Manual Review, Attach Scanned CV, Alert: Unreadable CV | Send scanned CVs to a person |
| 2. Read and hide personal data | Read Name and Email, Hide Personal Data | Read the contact details and remove them from the text used in the evaluation |
| 3. Job and duplicates | Get Job Requirements, Find Past Applications, Check Duplicate, Already Applied?, Alert: Duplicate | Load the requirements and stop repeated applications |
| 4. AI compares, code verifies | Screen CV with AI, Verify Evidence and Score | Find the quotes, verify them and calculate the score |
| 5. A person decides | Save Candidate, Attach Original CV, Recruiter Decision, Update Candidate, Write Decision Log, Draft Email to Candidate | Wait for the recruiter, record the decision and prepare the email |

## Key design decisions

- **The AI doesn't give the score.** It only finds evidence. The score is calculated in code with fixed rules, and a must-have requirement counts double.
- **No invented evidence:** if the AI returns a quote that isn't in the CV, it gets no points and is marked for review.
- **Blind evaluation:** the AI step that compares the CV doesn't receive the name, contact details or labeled personal data, such as date of birth or marital status.
- **Protection against hidden instructions:** the CV is treated as data. Text that looks like instructions for the AI is flagged for the recruiter.
- **Human in the loop:** no candidate is rejected automatically and no email is sent automatically. Every decision is saved with a reason.
- **Duplicates checked first:** a repeated application stops before the evaluation, so it doesn't create a second record.

## Error handling

A separate error workflow catches unexpected failures, saves them in Airtable and sends a Slack alert with the failed node, the error message and a link to the execution. If Airtable is the service that fails, the alert is still sent.

Inside the main workflow, external calls retry automatically, scanned PDFs go to manual review, and the recruiter is told if the original CV couldn't be attached.

## Results

Evidence for the recruiter in Slack:

![Slack evidence](images/02-slack-evidence.png)

The full original CV, saved in the candidate's profile:

![Full CV](images/03-full-cv.png)

The recruiter's decision:

![Recruiter decision](images/04-recruiter-decision.png)

Candidates in Airtable:

![Airtable candidates](images/05-airtable-candidates.png)

Email draft in Gmail:

![Email draft](images/06-email-draft.png)

## Tech stack

- **n8n** (workflow automation and forms)
- **Google Gemini** (contact details and evidence, with structured output)
- **Airtable** (jobs, candidates, decision log and error log)
- **Slack** (recruiter decision and alerts)
- **Gmail** (email drafts)
- **JavaScript** (privacy, evidence check and scoring in Code nodes)

## How to use it

1. Import [`workflows/ai-recruiting-agent.json`](workflows/ai-recruiting-agent.json) and [`workflows/error-handler.json`](workflows/error-handler.json) into n8n.
2. Create an Airtable base with four tables:
   - **Jobs:** `Position | Status | Must have | Nice to have` (one requirement per line, status `Open`)
   - **Candidates:** `Name | Email | Position | Status | Score | Match | Summary | Evidence | Interview questions | Flags | Applied at | CV | Decision reason | Recruiter notes` (`CV` is an attachment field)
   - **DecisionLog:** `Candidate | Position | AI score | AI match | Human decision | Reason | Notes | Decided at | Execution ID`
   - **ErrorLog:** `Workflow | Node | Error | Execution URL | Date`
3. In the **Config** node of both workflows, replace `YOUR_AIRTABLE_BASE_ID` and set your Slack channel. In the main workflow, also replace `YOUR_CANDIDATES_TABLE_ID`.
4. Connect your Airtable, Slack, Google Gemini and Gmail credentials. The two **Attach** nodes need an Airtable personal access token.
5. Select the error handler in the main workflow's settings (Settings → Error Workflow).
6. Run the workflow and upload a CV in PDF.

## Possible improvements

- OCR for scanned CVs.
- Receive CVs from an email inbox or a careers page.
- Connect it to an applicant tracking system such as Teamtailor.

## About me

**Josefina Giannelli Bozzini**, AI Automation Specialist

[LinkedIn](https://www.linkedin.com/in/josefina-giannelli-bozzini) · [GitHub](https://github.com/josefinagiannellibozzini-777)
