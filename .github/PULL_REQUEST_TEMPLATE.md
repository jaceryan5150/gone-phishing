## Summary

<!-- One or two sentences: what does this PR do and why. -->

## Related issue

<!-- Link to the issue this PR addresses, if applicable. Use "Closes #N" or "Refs #N". -->

## Type of change

- [ ] Bug fix (non-breaking)
- [ ] New feature (non-breaking)
- [ ] Breaking change (existing behavior changes)
- [ ] Documentation only
- [ ] New playbook contribution (see [.github/ISSUE_TEMPLATE/playbook_contribution.md](ISSUE_TEMPLATE/playbook_contribution.md) for content requirements)
- [ ] New BYOM adapter
- [ ] Security hardening (please coordinate via [SECURITY.md](../SECURITY.md) first if exploitable)

## Test plan

<!--
How did you verify this works? Be specific.
- For features: which test cases cover the new behavior
- For bug fixes: the regression test that would have caught this
- For docs: where you verified links / examples
-->

## Checklist

- [ ] Tests pass locally (`pytest tests/ -v`)
- [ ] New features have tests; bug fixes have regression tests
- [ ] Code is formatted (`black .`)
- [ ] No new lint errors (`ruff check .`)
- [ ] Commit messages follow conventions in [CONTRIBUTING.md](../CONTRIBUTING.md)
- [ ] If a dependency was added, it's pinned in `requirements.txt`
- [ ] If config changed, `.env.example` is updated
- [ ] If user-facing behavior changed, README is updated
- [ ] If a new failure mode was introduced, [SECURITY.md](../SECURITY.md) is updated if relevant

## Anything reviewers should know

<!-- Tradeoffs you considered, alternative approaches you ruled out, follow-up work this enables. -->
