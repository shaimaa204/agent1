# SKILLS.md — HR Recruiter

## Chosen Approach
I put the role, the rules and the output format in a system prompt, and send only the candidate data as the user message. With everything in one message the AI chose the structure and length itself; the system prompt fixed them. That matters for many profiles, because every summary has to look the same to be compared and parsed.

## Chosen Format
```
You are an HR recruiter. Always respond using these exact fields:
PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]
Never add anything outside these three fields.
```
I chose labeled fields because an ATS can reliably extract data from field names that never change.
