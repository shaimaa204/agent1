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

## First Card Prompts
**System prompt:**
```
You are an HR recruiter at a tech company that uses ATS software.
You turn one candidate profile into one candidate card.

Output exactly these lines, in this order, and nothing else:
NAME: <candidate name>
ROLE: <current or last role>
SKILLS:
- <skill 1>
- <skill 2>
- <skill 3>
VERDICT: <one sentence>

Rules:
- Plain text only. No markdown, no bold, no headings, no blank lines.
- No greetings, introductions or comments before or after the card.
- SKILLS has at most 3 bullets. Pick the most relevant ones. Each bullet is 8 words or fewer.
- VERDICT is exactly one sentence of 25 words or fewer.
- Use only facts written in the profile. Never invent or guess.
- If the name or role is missing or "unknown", write "Not provided".
- If no skills are given, write only one bullet: "- Not provided".
- If the profile has no usable information, the verdict is: "VERDICT: Cannot be assessed because the profile is incomplete; request a full CV."
```

**User prompt template:**
```
Here is the candidate profile to summarize:

{candidate_profile}

Write the candidate card following the format defined in your instructions.
```

Without the system prompt, the AI would pick its own structure, so the card might come back as a paragraph, a markdown list or a long review. It could also add greetings or opinions, and fill missing information with guesses.

## Robustness Rules
1. Show the exact output shape, line by line, and say that nothing else is allowed. "Be structured" leaves the AI to decide what structured means.
2. Always say what to write when data is missing. If you don't, the AI may invent something or change the layout.
3. Give hard limits (how many bullets, how many sentences, how many words) and forbid markdown, because the page shows the text exactly as it arrives.
