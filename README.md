# DigiATS: an AI-assisted recruitment portal for an agency's hiring team

> Case study. The code is private (it belongs to my employer); this page describes what I built and how.

**Role:** designed and built it · **When:** 2026 · **Stack:** vanilla JS front end, Python on AWS Lambda, API Gateway, MongoDB, DynamoDB, EventBridge, OpenAI and DeepSeek APIs, Gmail API

## The problem

The agency hired through job portals that sent hundreds of CVs per role. Recruiters read each one by hand, kept scores in spreadsheets, wrote interview questions from scratch for every opening and sent rejection emails one at a time. Hiring managers couldn't see why one candidate was ranked above another, and a strong CV could sit unread for a week.

## What I built

A recruitment portal (applicant tracking system) the hiring team uses for every opening, from the job advert to the hire.

| | |
|---|---|
| CVs held | **~2,700**, across 26 job openings |
| Bulk upload | a ZIP or dozens of PDFs and Word files at once, read in the browser |
| CV scoring | every CV scored against the job description, KPIs and the recruiter's own weighted criteria, with a breakdown and the evidence behind each score |
| Interviews | AI-drafted standard questions per job, per-question notes, and a final-interview scorecard the AI reads into a recommendation |
| Assistant | a chat that sees every candidate and comment: "who has B2B SaaS experience?", tables, CSV export |
| Emails | rejections and interview invites scheduled to send later from the recruiter's own Gmail |

```mermaid
flowchart LR
  R[Recruiter web app] -->|ZIP / PDF / DOCX<br/>read in the browser| R
  R --> G[API Gateway]
  G --> DB[Records Lambda<br/>jobs, candidates, notes]
  DB --> M[(MongoDB)]
  G --> S[Scoring Lambda]
  S --> O[OpenAI:<br/>name, scores, evidence]
  G --> A[Assistant + interview AI<br/>shared LLM router]
  G --> E[Email scheduler]
  E --> D[(DynamoDB:<br/>queued emails, Gmail tokens)]
  EB[EventBridge<br/>every 5 minutes] --> X[Dispatcher Lambda]
  D --> X
  X --> GM[Gmail API<br/>sends as the recruiter]
```

## Decisions worth explaining

- **The recruiter sets the weights, not the model.** Each job carries its own criteria (experience, skills, responsibilities, KPIs or anything the recruiter adds) with a weight in percent. The model scores each criterion and quotes the CV line it relied on, so a hiring manager can disagree with a specific point instead of a single opaque number.
- **Files are read in the browser.** PDFs, Word files and ZIPs are opened client-side, so a 50-CV upload doesn't time out a Lambda, and only the text and the original file are sent on.
- **Interview questions live on the job, scores live on the candidate.** Rewording a question carries to every candidate on that job without disturbing a score already given. A job nobody has edited falls back to a standard set, so the scorecard works on day one.
- **The final-interview AI is told what to weigh and what it may cite.** It returns a recommendation, a fit score, a rating per trait with the evidence it read, and the questions still worth asking, and it may cite only what the interviewer's notes contain.
- **Emails go from the recruiter's own Gmail**, not a no-reply address, so candidates can reply and the thread stays in the recruiter's inbox. Each recruiter connects once; the dispatcher is standard-library Python with no third-party packages, and a failed send says so on the candidate instead of looking delivered.

## Things that went wrong, and what I changed

- **The assistant invented four applicants.** Asked for "the next batch" of a 40-person shortlist, it produced ranks 11 to 14 with names, scores and CV evidence for people who never applied. Telling the model not to do this wasn't a fix, because it had already been told. Three mechanical changes instead: the app fetches the next batch of real CVs itself before the model is asked anything; every prompt lists exactly which CVs the conversation has seen; and any name in an answer that matches no candidate is flagged under the answer.
- **Twenty-six job rows took 49 seconds to load.** The CV list was the obvious suspect and was already fast. The real cause was two counts per job, 52 in a row, on a collection with no indexes whose documents each held a whole CV, so every count dragged thousands of PDFs through the database. One grouped query over a covering index replaced the 52 counts.
- **A lapsed sign-in looked like data loss.** An hour after signing in, every request was refused and the page read the refusal as "no jobs found". The page now keeps the platform's 30-day session, renews it on open, and says the sign-in expired and the records are safe.
- **Twenty-five job descriptions filled the assistant's whole context.** Jobs and candidates shared one size cap, cut at the end, so on 835 candidates the assistant saw none of them and said it had no CVs. Jobs now get their own budget and shrink to fit (full, then trimmed, then headline only), candidates fill the rest with shorter summaries before anyone is dropped, and the job on screen always keeps its full description. It went from 0 to 225 of 835 candidates in view.

## Result

Recruiters upload a role's CVs in one go and start from a ranked, explained shortlist instead of an unread pile; interview notes and scores sit on the candidate where the hiring manager can see them; and the rejection emails go out on schedule without anyone remembering to send them.
