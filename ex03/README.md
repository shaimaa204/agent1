# Exercise 03 — Three Profiles, One Format

## Format Robustness

**Which candidate broke the format and what happened:**
Candidate 2, in the prose version. The AI wrote that she currently works at a 300-bed hospital in Accra, mixing her current role with her past experience. Candidate 1 also got "I recommend" while the others were in the third person. I added two rules to the prose prompt: use only the Current role line in sentence 1, and always write in the third person.

**How I handled the incomplete profile:**
My system prompt says what to write when data is missing ("Not provided"), forbids guessing, and gives a fixed verdict asking for a full CV.

**How I adapted for the prose version:**
The manager said Legal does not allow field labels, so removing the labels was not enough. I replaced the line-by-line template with 3 sentences in a fixed order, banned bullets and labels, and rewrote the missing-data rule as full sentences.
