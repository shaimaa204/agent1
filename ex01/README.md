# Exercise 01 — Format as a Constraint

## Format Tests

Profile used for all 3 tests:
```
Name: Sophie Bernard
Experience: 3 years as customer support manager
Skills: conflict resolution, CRM tools, English (fluent)
Education: Bachelor in Business Administration
```

### Format A — Labeled fields
System prompt:
```
You are an HR recruiter. Always respond using these exact fields:
PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]
Never add anything outside these three fields.
```

Result:
```
PROFILE: Sophie Bernard is a customer support manager with three years of experience and a Bachelor in Business Administration.
STRENGTHS: She brings valuable skills in conflict resolution, CRM tools, and fluent English communication.
WATCH OUT: Her profile lacks quantifiable performance metrics demonstrating her managerial impact and customer support outcomes.
```

### Format B — Bullet list
System prompt:
```
You are an HR recruiter. Always respond with a bullet list only.
No introduction, no conclusion.
Each bullet is one sentence maximum.
```

Result:
```
- Sophie Bernard has three years of relevant leadership experience as a customer support manager.
- Her Bachelor in Business Administration provides a solid academic foundation for operational and management roles.
- She possesses essential customer service competencies, including conflict resolution and proficiency with CRM tools.
- Her fluency in English makes her well-suited for international environments or English-speaking support teams.
- An initial interview should assess the size of the teams she previously led and the specific CRM platforms she has utilized.
```

### Format C — One-line verdict
System prompt:
```
You are an HR recruiter. Respond with exactly one sentence.
Start with SHORTLIST or PASS followed by a colon and your reason.
```

Result:
```
SHORTLIST: Sophie brings three years of relevant customer support management experience alongside strong conflict resolution skills, CRM proficiency, fluent English, and a Bachelor in Business Administration.
```

### Recommendation
I recommend Format A, labeled fields, because the same field names appear every time, so an ATS can extract them and the committee can compare candidates line by line. A bullet list has no fixed meaning per line, and a one-line verdict loses most of the information.
