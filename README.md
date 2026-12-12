# codespell pre-commit hook

pre-commit hook of codespell with conda as a `language` / package manager.

For pre-commit: see [here](https://github.com/pre-commit/pre-commit)

For codespell: see [here](https://github.com/codespell-project/codespell)

## Using codespell with pre-commit and conda:

Add this to your `.pre-commit-config.yaml`

```yaml
 - repo: https://github.com/danyeaw/pre-commit-mirrors-codespell
   rev: ''  # Use the sha / tag you want to point at
   hooks:
     - id: codespell-conda
```
