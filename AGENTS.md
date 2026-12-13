# Writing

Always use the `humanizer:humanizer` skill in embedded mode before writing a commit message, pull request title, or pull request description.

# Skill changes

Always evaluate changed skills on realistic tasks before calling the work complete. Output quality takes priority over token savings.

- For existing skills, run the previous and proposed versions independently with identical inputs, model settings and tools. Use [EVALS.md](EVALS.md) and add a case for any changed behavior it misses.
- Check actual artifacts and side effects. Use a blind independent reviewer for subjective comparisons. Structural validation alone cannot establish quality.
- Fix regressions or restore the affected guidance and rerun. Report outstanding failures, blocked checks and untested behavior. Limit parity claims to the cases that passed.
- Report instruction and reference costs separately from measured run costs. Label estimates.
