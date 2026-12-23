# Exercise 02 — First Card in Code

`USER_PROMPT` in `article.py` is one fixed request, while `USER_PROMPT_TEMPLATE` has a `{candidate_profile}` placeholder that the script replaces with each candidate's text before sending it. This matters because one template and one format can process any number of candidates without rewriting the prompt.
