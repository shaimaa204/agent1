# Exercise 00 — Two Layers, One AI

## System Prompt Observations

### Test A — everything in one message
Message:
```
You are an HR recruiter. Summarize this candidate:
Name: Alice Martin. 5 years in marketing.
Skills: SEO, copywriting, project management.
```

Result:
```
**Candidate Summary: Alice Martin**

**Overview:**
Alice Martin is a mid-level marketing professional with 5 years of industry experience. She brings a practical combination of hands-on content creation, technical optimization, and organizational oversight.

**Core Competencies:**
* **Content & Visibility (SEO & Copywriting):** Capable of producing engaging copy while ensuring content is structured for search engine performance and organic growth.
* **Execution & Delivery (Project Management):** Experienced in coordinating timelines, workflows, and deliverables, bridging the gap between creative production and campaign execution.

**Potential Role Fit:**
Alice is well-suited for roles that require both strategic coordination and tactical execution, such as **Content Marketing Manager**, **Digital Marketing Specialist**, or **Marketing Project Lead**. 

**Recommended Next Steps for Screening:**
* Verify the scale of projects managed (e.g., team size, budgets, cross-functional collaboration).
* Request concrete examples or metrics demonstrating the impact of her SEO and copywriting initiatives.
* Assess familiarity with specific marketing tech stacks and analytics tools.
```

### Test B — system prompt, then user message
System prompt:
```
You are an HR recruiter at a tech company that uses ATS software.
You write concise, structured candidate summaries.
Respond in plain text, 3 sentences maximum.
Never add greetings, opinions, or extra commentary.
```

User message:
```
Name: Alice Martin. 5 years in marketing.
Skills: SEO, copywriting, project management.
Write a summary.
```

Result:
```
Candidate: Alice Martin. Experience: 5 years in marketing. Skills: SEO, copywriting, and project management.
```
